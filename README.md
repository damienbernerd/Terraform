# README - Terraform Docker Tutorial

## 1. Infrastructure as Code

Terraform permet de définir votre infrastructure avec du code déclaratif. Au lieu de créer manuellement des conteneurs Docker, vous décrivez l'état désiré dans des fichiers `.tf` et Terraform s'occupe de créer, modifier ou détruire les ressources pour atteindre cet état.

## 2. Install

Installation de Terraform et configuration du provider Docker :
- Téléchargement et installation de Terraform
- Configuration du provider Docker dans `main.tf`
- Initialisation avec `terraform init`

## 3. Build

Création de votre première infrastructure :
- Définition des ressources Docker (image et conteneur)
- Commande `terraform plan` pour prévisualiser les changements
- Commande `terraform apply` pour créer les ressources

## 4. Change

Modification de la configuration existante :
- Changement des paramètres du conteneur (ports, nom, etc.)
- Utilisation de `terraform plan` pour voir les modifications
- Application des changements avec `terraform apply`

## 5. Destroy

Suppression de l'infrastructure :
- Commande `terraform destroy` pour supprimer toutes les ressources créées
- Nettoyage complet de l'environnement

## 6. Variables

Utilisation de variables pour rendre la configuration réutilisable :
- Définition de variables dans `variables.tf`
- Utilisation des variables dans la configuration principale
- Passage de valeurs via des fichiers `.tfvars` ou en ligne de commande

## 7. Outputs

Extraction d'informations sur les ressources créées :
- Définition d'outputs pour afficher l'ID du conteneur, les ports, etc.
- Affichage automatique après `terraform apply`
- Consultation avec `terraform output`
