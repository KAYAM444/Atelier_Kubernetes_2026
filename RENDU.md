# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** ALLAOUIDDINE Kayam
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >`kubectl get nodes` affiche **3 nœuds**, tous en `Ready` et en version k3s v1.35.5 :
   > - `k3d-lab-server-0`, rôle `control-plane` : c'est le « master ». Il héberge l'API Server, le scheduler, le controller-manager et la base d'état du cluster. Il reçoit les commandes `kubectl`, décide sur quels nœuds placer les pods et maintient l'état désiré.
   > - `k3d-lab-agent-0` et `k3d-lab-agent-1`, rôle `<none>` : ce sont les deux **workers**. Ils exécutent les pods applicatifs grâce à leur kubelet et à leur runtime containerd.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >`docker ps` montre **4 conteneurs** :
   > - `k3d-lab-server-0`, `k3d-lab-agent-0` et `k3d-lab-agent-1` (image `rancher/k3s:v1.35.5-k3s1`) : ce sont les 3 nœuds du cluster, un conteneur par nœud ;
   > - `k3d-lab-serverlb` (image `k3d-proxy`, basée sur nginx) : c'est le **load balancer** du cluster, pas un nœud Kubernetes. Il publie le port `8081->80` (le trafic HTTP vers Traefik, pour l'Ingress) et le port `33051->6443` (l'accès à l'API Server, utilisé par `kubectl`).
   > Concrètement, un nœud k3d est donc un **conteneur Docker qui exécute k3s** en mode server (control plane) ou agent (worker). Chaque nœud possède sa propre IP sur le réseau Docker `k3d-lab` et son propre containerd, dans lequel tournent les pods. On simule ainsi plusieurs machines sur une seule VM.
   > Remarque : au premier essai, `k3d-lab-server-0` redémarrait en boucle (`Up 1 second` dans `docker ps`, `ServiceUnavailable` côté `kubectl`). Le cloud-controller-manager de k3s s'arrêtait sur une erreur de droits (`forbidden`). J'ai recréé le cluster avec `--k3s-arg "--disable-cloud-controller@server:0"` et il est maintenant stable.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >`kubectl create deployment web --image=nginx` a créé **3 objets en cascade** :
   > - un **Deployment** `deployment.apps/web` : il décrit l'état désiré (1 réplica de l'image `nginx`) ;
   > - un **ReplicaSet** `replicaset.apps/web-68d995574f`, créé par le Deployment : il garantit que le nombre de pods voulu tourne en permanence (DESIRED 1 / CURRENT 1) ;
   > - un **Pod** `pod/web-68d995574f-647zf`, créé par le ReplicaSet : c'est lui qui exécute le conteneur nginx. Il est passé de `ContainerCreating` à `Running` le temps de télécharger l'image.
   > Le nom du pod reprend la chaîne de parenté : `web` (Deployment), puis `68d995574f` (hash du ReplicaSet), puis `647zf` (suffixe aléatoire du pod).
   > Le **Service** `service/web` (ClusterIP 10.43.11.46, port 80) n'a pas été créé par `create deployment` mais par `kubectl expose`. Le service `kubernetes` (10.43.0.1:443) existait déjà : c'est l'accès interne à l'API Server.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Dans `kubectl get pods -w`, l'ancien pod `web-68d995574f-647zf` est passé en `Terminating`, puis en `Completed`. **Au même moment**, un nouveau pod `web-68d995574f-2wvlf` est apparu et a enchaîné `Pending`, `ContainerCreating`, puis `Running` en 6 secondes environ. Le pod a donc **changé de nom**. Le préfixe `web-68d995574f`, lui, est resté le même, car c'est toujours le même ReplicaSet.
   > Pourquoi : j'ai supprimé un pod, mais pas le Deployment. Le ReplicaSet a constaté un écart entre l'état désiré (1 pod) et l'état réel (0 pod) et en a aussitôt recréé un. C'est la **boucle de réconciliation** de Kubernetes, qui assure l'auto-réparation. Après coup, `kubectl get all` affiche de nouveau `READY 1/1`.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >**Non.** Après la suppression du pod `web-68d995574f-2wvlf` et la relance du tunnel, la page affiche de nouveau *Welcome to nginx!*.
   > La modification (`echo ... > /usr/share/nginx/html/index.html`, faite avec `kubectl exec`) n'existait que dans le système de fichiers de **ce** conteneur. Ce système de fichiers est **éphémère** : il disparaît avec le pod. Le ReplicaSet a recréé un nouveau pod à partir de l'image `nginx` d'origine, qui contient la page par défaut. Modifier un conteneur à la main n'est donc pas persistant. Il faut décrire le contenu voulu **en dehors** du conteneur (ConfigMap, volume, image personnalisée), ce que fait l'exercice 4.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Même lancé sur `svc/web`, un `kubectl port-forward` ne passe pas par le Service. Au démarrage, il choisit **un seul pod** derrière le Service et ouvre un tunnel direct vers ce pod, via l'API Server et le kubelet. Quand ce pod est supprimé, le tunnel perd sa cible et le processus s'arrête avec une erreur dans `/tmp/web.log`. Il ne bascule pas automatiquement vers le nouveau pod, il faut le relancer. C'est pour ça que le `port-forward` est un outil de debug et pas une vraie exposition : en production, on utilise un Service exposé ou un Ingress.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >`kubectl create` est **impératif** : c'est un ordre ponctuel (« crée cet objet »). Il échoue si l'objet existe déjà (`AlreadyExists`) et ne sert pas à faire des mises à jour.
   > `kubectl apply -f` est **déclaratif** : on décrit l'**état désiré** dans un fichier YAML. Kubernetes crée l'objet s'il n'existe pas, sinon il compare avec l'existant et n'applique que les différences. On peut le relancer sans risque : sans modification, j'ai obtenu `configmap/site-html unchanged`, `deployment.apps/site unchanged` et `service/site unchanged`. Après avoir modifié le texte de la page, seule la ConfigMap est passée en `configured`. Les fichiers sont versionnés dans Git, qui devient la source de vérité (GitOps).

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le `selector` (`app: site`) indique au Service **quels pods cibler** : il référence tous les pods prêts qui portent ce label dans ses EndpointSlices, et répartit le trafic entre eux. Par exemple, l'EndpointSlice `site-k6vfp` pointait vers `10.42.0.7:80`, l'IP du pod `site`. Les pods sont éphémères et changent d'IP à chaque recréation. Le Service, lui, garde une adresse stable (ClusterIP `10.43.102.73`, nom DNS `site`) et suit automatiquement les nouveaux pods.
   > Si le selector ne correspond à aucun pod, le Service est créé sans erreur mais **n'a aucun endpoint** : `kubectl get endpointslices` n'affiche aucune adresse, et les requêtes échouent (connexion refusée ou timeout). C'est une panne silencieuse, à vérifier en priorité lors d'un diagnostic.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
NAME                    READY   STATUS    RESTARTS   AGE     IP           NODE               NOMINATED NODE   READINESS GATES
   site-6c8d59dccd-6bc65   1/1     Running   0          2m52s   10.42.2.10   k3d-lab-server-0   <none>           <none>
   site-6c8d59dccd-p8k8k   1/1     Running   0          2m38s   10.42.1.6    k3d-lab-agent-1    <none>           <none>
   site-6c8d59dccd-qvpbc   1/1     Running   0          2m45s   10.42.0.9    k3d-lab-agent-0    <none>           <none>
   ```
   > Les 3 réplicas sont répartis sur **les 3 nœuds**, un par nœud, y compris `k3d-lab-server-0` : avec k3s, le control plane n'a pas de taint `NoSchedule` par défaut. Le scheduler étale les réplicas pour limiter l'impact de la perte d'un nœud.

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le nouveau pod `site-647459d6b6-xvt6d` était en **`ImagePullBackOff`** (0/1). Il est passé par `ErrImagePull`, puis Kubernetes a réessayé avec un délai croissant (événements `Pulling` puis `Back-off pulling image`).
    > La cause exacte est donnée par `kubectl describe pod <pod>` (section Events) ou par `kubectl get events --sort-by=.lastTimestamp | grep 9.99` :
    > `Failed to pull image "nginx:9.99": rpc error: code = NotFound desc = ... docker.io/library/nginx:9.99: not found`
    > Le tag `9.99` n'existe pas sur Docker Hub : containerd n'a pas pu résoudre la référence de l'image.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >**Oui.** Pendant que le pod en `9.99` était en `ImagePullBackOff`, `curl localhost:8080` renvoyait toujours `<h1>Bienvenue sur mon site</h1>`.
    > C'est grâce à la stratégie **RollingUpdate** (maxSurge 25 %, maxUnavailable 25 %). Avec 3 réplicas, Kubernetes peut créer au plus **1 pod en plus** et ne rendre **aucun pod indisponible** (25 % de 3, arrondi vers le bas, donne 0). Il a donc créé un seul nouveau pod en 9.99 et n'a supprimé aucun ancien pod tant que ce nouveau pod n'était pas prêt. Comme il ne l'est jamais devenu, les 3 pods en 1.28 (`site-6c8d59dccd-6bc65`, `-p8k8k`, `-qvpbc`) sont restés `Running`.
    > Le Service n'envoie du trafic qu'aux pods prêts (Ready). Le pod cassé n'a donc jamais reçu de requêtes. Le rollout est resté bloqué sans couper le service, puis `kubectl rollout undo` a rétabli la version 1.28, et `kubectl diff` a confirmé que le cluster correspondait de nouveau aux fichiers.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://effective-yodel-5gqpxp576vr5cpvr7-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >`kubectl get deploy mario -o yaml` affiche bien le Deployment créé depuis Portainer. Il a la même structure que ceux créés en ligne de commande : selector `app: mario`, 1 réplica, stratégie RollingUpdate 25 %/25 %, image `sevenajay/mario:latest`, ReplicaSet `mario-5cfb955858`. Il y a deux différences :
    > - Portainer a ajouté ses propres **labels** de suivi (`io.portainer.kubernetes.application.owner: admin`, `...stackid: "1"`, etc.) ;
    > - on ne trouve pas l'annotation `kubectl.kubernetes.io/last-applied-configuration` que laisse `kubectl apply`.
    > **Oui, ils parlent au même composant : l'API Server** (kube-apiserver, sur le nœud control-plane `k3d-lab-server-0`). `kubectl` l'appelle depuis le Codespace (via le load balancer, port 6443). Portainer tourne dans le cluster et l'appelle de l'intérieur, avec son ServiceAccount et les droits RBAC donnés à l'installation. L'API Server est le point d'entrée unique du cluster : interface graphique, CLI ou contrôleurs, tous lisent et écrivent le même état par lui. C'est pour ça qu'un objet créé dans Portainer est immédiatement visible avec `kubectl`, et inversement.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > **A — Ingress :** j'ai créé un Ingress `site` (classe `traefik`, chemin `/` vers le Service `site:80`). Le site répond sur le port 8081 via le load balancer k3d puis Traefik. Contrairement au `port-forward`, l'Ingress passe par le **Service**, qui suit les pods : il n'y a rien à relancer quand les pods changent. Après `kubectl delete pod -l app=site`, la première requête n'a rien renvoyé, car les 3 pods avaient été supprimés en même temps et aucun n'était encore prêt. Quelques secondes plus tard, le site répondait de nouveau, sans aucune intervention.
    > **B — Probes et ressources :** j'ai ajouté une `readinessProbe` HTTP sur `/:80` ainsi que des `requests` (50m CPU / 32Mi) et des `limits` (100m CPU / 64Mi). Le rolling update s'est déroulé normalement. Avec une probe sur `/nope`, nginx répondrait 404 : les nouveaux pods resteraient en `0/1 Running` sans jamais devenir Ready, le rollout se bloquerait et le trafic continuerait d'aller vers les anciens pods.
    > **C — Drain :** `kubectl drain k3d-lab-agent-0` a d'abord marqué le nœud non planifiable (cordon), puis a évincé ses pods (`mario`, `site`, `web`, `coredns`, `helm-install-traefik`). Le DaemonSet `svclb-traefik` a été ignoré. Les ReplicaSets ont recréé les pods sur `agent-1` et `server-0`. Après `uncordon`, les pods **ne sont pas revenus** sur agent-0 : Kubernetes ne déplace jamais un pod qui tourne, le nœud ne sert qu'aux pods créés ensuite.
    > **D — Namespaces :** j'ai créé un namespace `prod` et déployé une seconde copie du site avec `kubectl apply -n prod -f k8s/site/`. Les objets portent les mêmes noms (`site`, `site-html`) que dans `default`, sans conflit, et le Service `prod/site` a sa propre ClusterIP (10.43.131.247). L'isolation est visible dans Portainer en changeant de namespace.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
