# kubernetes-docker
Mise en place un cluster Kubernetes fonctionnel de 3 nœuds (1 Master + 2 Workers)
Objectifs du TP
1.	Mettre en place un cluster Kubernetes fonctionnel de 3 nœuds (1 Master + 2 Workers)
2.	Conteneuriser l’application StockManagerCI (JavaFX) et sa base MySQL
3.	Déployer les conteneurs via des Deployments et Services Kubernetes
4.	Garantir que l’application est disponible sur les 2 nœuds workers
5.	Démontrer que tout fonctionne (vidéo de 5 min maximum)


PLAN COMPLET
1.	Préparation des 3 VMs (hostnames, IPs, prérequis)
2.	Installation Docker + containerd
3.	Installation Kubernetes (avec correction Trixie/sqv)
4.	Initialisation du cluster (Master + jonction Workers)
5.	Construire l’image Docker de l’application
6.	Publier l’image (Docker Hub ou import direct)
7.	Déployer MySQL avec script SQL pré-chargé
8.	Déployer l’application JavaFX (Deployment + Service)
9.	Accéder à l’app via navigateur
10.	Démonstration vidéo


