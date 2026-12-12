
**Nom / Prénom :** Boyer Tom
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > `kubectl get nodes` liste 3 nœuds. Le premier, `server-0`, est le control-plane (le « master ») : il gère le cluster et décide sur quel nœud chaque application doit tourner. Les deux autres, `agent-0` et `agent-1`, sont des workers : ils exécutent réellement les applications.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` affiche 4 conteneurs : `k3d-lab-server-0`, `k3d-lab-agent-0` et `k3d-lab-agent-1` (image k3s), ainsi que `k3d-lab-serverlb` (image k3d-proxy). Ce dernier est un load balancer et non un nœud : il sert à faire entrer le trafic dans le cluster. Avec k3d, un nœud n'est donc pas une vraie machine mais un conteneur Docker qui exécute k3s, une version allégée de Kubernetes.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > `kubectl create deployment` crée un Deployment (`deployment.apps/web`). Celui-ci génère automatiquement un ReplicaSet (`replicaset.apps/web-68d995574f`), qui lance à son tour un Pod (`web-68d995574f-...`). Le service `web` provient de la commande `kubectl expose`, tandis que le service `kubernetes` était déjà présent dans le cluster.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Un nouveau pod est apparu aussitôt, avec un nom différent. Le ReplicaSet a pour mission de garantir le nombre de pods souhaité (ici 1) : dès qu'un pod disparaît, il en recrée un pour compenser.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, c'est la page « Welcome to nginx! » qui s'est de nouveau affichée. Le système de fichiers d'un conteneur est perdu avec lui. Le nouveau pod a démarré depuis l'image nginx d'origine, qui ne contient pas ma modification manuelle.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Même lorsqu'on le lance sur le Service, le `port-forward` se connecte à un seul pod, choisi au moment où le tunnel s'ouvre. La suppression de ce pod a coupé la connexion, et le tunnel ne bascule pas de lui-même vers le nouveau pod. Il faut donc le relancer.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` crée une ressource et renvoie une erreur si elle existe déjà. `kubectl apply` fonctionne de façon déclarative : on décrit l'état souhaité dans un fichier YAML, et Kubernetes crée la ressource si elle est absente ou la met à jour si le fichier a été modifié.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` désigne, via les labels (ici `app: site`), les pods vers lesquels le trafic est envoyé. Le Service offre ainsi une adresse stable, même quand les pods sont remplacés. Si aucun pod ne correspond, le Service existe bien mais n'a aucune destination (aucun endpoint, visible avec `kubectl get endpoints site`) : les requêtes échouent.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
site-69bc8c4f9b-jbz5n   1/1     Running   0          29m   10.42.0.9   k3d-lab-agent-0    <none>           <none>
site-69bc8c4f9b-lf8fs   1/1     Running   0          29m   10.42.1.6   k3d-lab-server-0   <none>           <none>
site-69bc8c4f9b-v2s46   1/1     Running   0          29m   10.42.2.8   k3d-lab-agent-1    <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod est passé par `ErrImagePull`, puis `ImagePullBackOff` : il n'a jamais pu démarrer. C'est `kubectl describe pod -l app=site` qui a révélé la cause, dans la section Events : l'image `nginx:9.99` est introuvable parce que ce tag n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Lors d'une mise à jour, Kubernetes ne retire les anciens pods qu'une fois le nouveau prêt. Comme le nouveau pod n'est jamais devenu prêt, les anciens ont continué à servir le site.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://ideal-goldfish-v6vjpv4wpqw5cxjpr-8585.app.github.dev
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Le Deployment se retrouve avec `kubectl get deploy mario` (ou `kubectl get deploy mario -o yaml` pour avoir le détail). Oui, Portainer et `kubectl` s'adressent au même composant : l'API Server (kube-apiserver) du control plane. `kubectl` l'interroge depuis le terminal, Portainer depuis son interface web. Une ressource créée via Portainer est donc également visible avec `kubectl`.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > Je n'ai pas fait les bonus.

---
