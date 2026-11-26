# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :KASDI Mohamed 
**Groupe :Licence 3 informatique SRD

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds : server-0 est le control plane, il gère le cluster. agent-0 et agent-1 sont les workers, ils font tourner les pods.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > docker ps montre un conteneur par nœud, plus un load balancer. Dans k3d, un nœud est donc simplement un conteneur Docker qui fait tourner k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > La commande a créé un Deployment web, qui a créé un ReplicaSet web-68d995574f, qui a créé mon pod web-68d995574f-wc76r. Le Service web vient du kubectl expose.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Mon pod wc76r a été supprimé, et un nouveau pod s5gbr a été recréé tout de suite. Le ReplicaSet doit toujours garder 1 pod en vie, donc dès qu'il en manque un, il le recrée tout seul.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, après avoir relancé le tunnel, j'ai retrouvé la page Welcome to nginx!. Le nouveau pod repart de l'image nginx d'origine, et le fichier que j'avais modifié a été perdu, car le système de fichiers d'un conteneur est éphémère.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Le port-forward était attaché à un seul pod. Quand je l'ai supprimé, le tunnel a perdu la connexion (error: lost connection to pod dans /tmp/web.log). Il a fallu le relancer pour qu'il s'attache au nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > Create est impératif : il crée la ressource et échoue si elle existe déjà. apply est déclaratif : il lit mon fichier YAML et crée ou met à jour la ressource pour qu'elle corresponde.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le selector indique au Service quels pods reçoivent le trafic, grâce aux labels (app: site). S'il ne correspond à aucun pod, le Service n'a pas d'endpoints et le site ne répond plus.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```Kubernetes a réparti mes 3 réplicas sur les 3 nœuds : site-75775484b-4c7tx sur k3d-lab-agent-0, site-75775484b-4q96x sur k3d-lab-server-0 et site-75775484b-h6hvp sur k3d-lab-agent-1. C'est le scheduler qui a choisi où les placer.
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Mon pod site-fc576997-5xp2f est passé en ErrImagePull, puis en ImagePullBackOff. Avec kubectl describe pod, dans la section Events, j'ai vu nginx:9.99: not found : cette version de l'image n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui, mon site est resté en ligne. Kubernetes ne supprime pas les anciens pods tant que le nouveau n'est pas prêt. Comme le pod en nginx:9.99 n'a jamais démarré, mes anciens pods en nginx:1.28 ont continué à servir le site.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://ominous-fortnight-vp6q6xxwjr96cxwx5-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui. Avec kubectl get deploy mario, je retrouve bien le Deployment que j'ai créé dans Portainer. Les deux passent par l'API Server du cluster : Portainer n'est qu'une interface graphique au-dessus.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >'ai fait les bonus A et B. Avec l'Ingress (Traefik), mon site est accessible sur le port 8081 et reste en ligne même quand je supprime des pods, contrairement au port-forward. La readinessProbe fait que Kubernetes n'envoie du trafic qu'aux pods prêts, et les limites empêchent un pod de prendre trop de ressources.
---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
