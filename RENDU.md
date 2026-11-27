# Rendu — Atelier Kubernetes

**Nom / Prénom :** ABBAS Ilyas
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds, tous `Ready` : `k3d-lab-server-0` est le **control-plane** (master : API Server, scheduler, état du cluster, décide où placer les pods) ; `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les **workers**, qui exécutent les pods des applications.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` montre 4 conteneurs : les 3 nœuds (image `rancher/k3s`) et `k3d-lab-serverlb` (load balancer, image `k3d-proxy`). Dans k3d, un nœud est concrètement un **conteneur Docker** qui exécute k3s. Sur un cluster « vide », des pods système tournent déjà dans le namespace `kube-system` : coredns, traefik, metrics-server, local-path-provisioner, svclb-traefik.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un **Deployment** (`web`), qui crée un **ReplicaSet**, qui crée un **Pod**. Le **Service** `web` (ClusterIP, port 80) a été créé par `kubectl expose`.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Un nouveau pod avec un autre nom a été recréé immédiatement. Le ReplicaSet constate qu'il manque un réplica et en recrée un pour revenir à l'état désiré : c'est la **boucle de réconciliation** (auto-réparation).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. Le système de fichiers d'un conteneur est **éphémère** : le nouveau pod repart de l'image `nginx` d'origine, et la modification faite à la main est perdue.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Un `port-forward` vers un Service s'attache en réalité à **un seul pod**. Quand ce pod est supprimé, le tunnel n'a plus de cible et s'arrête : il faut le relancer.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `create` est **impératif** : on donne un ordre, et la commande échoue si la ressource existe déjà. `apply -f` est **déclaratif** : on décrit l'état désiré dans un fichier YAML (versionné dans Git), et Kubernetes crée ou met à jour la ressource pour l'atteindre. On peut le relancer autant de fois qu'on veut.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il sélectionne, par leurs **labels** (`app: site`), les pods qui reçoivent le trafic. S'il ne correspond à aucun pod, le Service n'a aucun endpoint (`kubectl get endpoints` est vide) et les requêtes n'aboutissent pas.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE    IP          NODE               NOMINATED NODE   READINESS GATES
   site-79b9767f8b-2vxq7   1/1     Running   0          37s    10.42.2.6   k3d-lab-agent-0    <none>           <none>
   site-79b9767f8b-fbcgj   1/1     Running   0          114s   10.42.0.8   k3d-lab-server-0   <none>           <none>
   site-79b9767f8b-zkn4n   1/1     Running   0          37s    10.42.1.7   k3d-lab-agent-1    <none>           <none>
   ```
   > Le scheduler a réparti les 3 pods sur les 3 nœuds, un par nœud. Avec k3s, le control plane accepte aussi des pods d'application.
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Statut `ErrImagePull` puis `ImagePullBackOff`. La commande `kubectl describe pod <pod>` donne la cause dans la section Events : `Failed to pull image "nginx:9.99" ... not found`. Le tag n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Pendant un rolling update, Kubernetes ne supprime les anciens pods que lorsque les nouveaux sont prêts. Le nouveau pod n'a jamais démarré, donc les 3 anciens pods (`nginx:1.28`) ont continué à servir le trafic. Retour à la version précédente avec `kubectl rollout undo`, puis `kubectl diff` pour vérifier l'alignement avec le YAML.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://supreme-potato-7vwqj7p6vw4j2xg6x-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > `kubectl get deploy mario -o yaml` montre un Deployment classique, identique à ceux créés en ligne de commande, avec seulement quelques labels et annotations ajoutés par Portainer. Dans Portainer, `site` et `web` apparaissent comme « External » car ils ont été créés hors de Portainer. Portainer et `kubectl` parlent au **même composant : l'API Server** de Kubernetes.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > Bonus A : Ingress Traefik sur le port 8081, le site reste accessible sans port-forward même quand on supprime des pods. Bonus B : readinessProbe HTTP sur `/` (port 80) et requests/limits de ressources (50m/100m CPU, 32Mi/64Mi mémoire).

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18