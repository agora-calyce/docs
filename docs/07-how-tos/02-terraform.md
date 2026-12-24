# Utilisation de Terraform

Cette page vise a détailler comment utiliser le provider Terraform sur la console Agora Calycé.

## Le provider

Le provider officiel pour Superphenix est mis à disposition sur la Registry officielle de Terraform :  
[https://registry.terraform.io/providers/Agora-Calyce/spx/latest/docs](https://registry.terraform.io/providers/Agora-Calyce/spx/latest/docs)

Cette documenation décrit l'ensemble des usages possibles.

Cependant, ce provider est générique pour toutes les instances Superphénix, il faut donc configurer son utilisation pour notre instance Agora Calycé, c'est ce que nous allons voir dans la suite.

---

## Configuration Console

Pour pouvoir utiliser Terraform, il vous faut un API Token ; voir la [page dédiée](../03-administration/01-son-compte.md#onglet-api-tokens) pour plus de détails.

- Créer un nouveau Token, préférablement avec une durée d'expiration :  
  ![Token create](./images/tf-token-create.png)
- Notez sa valeur :  
  ![Token created](./images/tf-token-created.png)
- Récupérez également des IDs de l'organisation et du projet que vous voulez utiliser :  
  Pour cela allez sur la page https://console.agoracalyce.com/organization/settings#1 en ayant sélectionné la bonne organisation  
  ![Projects list](./images/tf-projects-list.png)

Vous avez maintenant toutes les informations pour configurer Terraform.

---

## Configuration Terraform

On peut maintenant configurer le provider Terraform.

- Créez un fichier `.env` *en prenant bien soin de l'exclure de toute gestion de version (git & co)* :  
```properties
## URL de l'API pour Agora Calycé
export SPX_API_ENDPOINT="https://console.agoracalyce.com/tf-api"
## API Token créé à l'étape précédente
export SPX_API_TOKEN="b8975f251d655f**********************************************909c"
## Org ID récupéré à l'étape précédente
export SPX_ORGA_ID="********-****-****-****-************"
## Project ID récupéré à l'étape précédente
export SPX_PROJECT_ID="********-****-****-****-************"
```

Il existe des alternatives dans cette configuration, nous vous laissons vous reporter à la documentation officielle Terraform.

---

## Premier test

Créons un premier test d'Infra As Code :

- Exemple de fichier `providers.tf` :  
```terraform
terraform {
  required_providers {
    spx = {
      source  = "Agora-Calyce/spx"
      version = "0.1.3"
    }
  }
}

provider "spx" {
  ## Les valeurs suivantes sont passées via les variables
  ## d'environnement créées dans l'étape précédente.
  # endpoint   = 
  # api_token  = 
  # orga_id    = 
  # project_id = 
  
  ## Cette valeur permet de définir une AZ par défaut pour les ressources
  ## cela évite de répéter la valeur à chaque fois.
  az         = "fr01-lyo01"
}

```
- Exemple de fichier `main.tf` :  
```terraform
##########################################################################
# VPC management
resource "spx_vpc" "example" {
  name = "mon-vpc-terraform"
}
output "vpc_id" {
  value = spx_vpc.example.id
}
```

En lançant la création des ressources avec les commandes habituelles :  
```bash
# Chargement des variables sensibles
source .env
# Initialisation de l'env Terraform
terraform init
# Création (sans validation) des ressources
terraform apply -auto-approve
```

On obtient le résultat suivant :  
```text
Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # spx_vpc.example will be created
  + resource "spx_vpc" "example" {
      + az         = (known after apply)
      + id         = (known after apply)
      + name       = "mon-vpc-terraform"
      + orga_id    = (known after apply)
      + project_id = (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + vpc_id = (known after apply)
spx_vpc.example: Creating...
spx_vpc.example: Creation complete after 1s [id=spx-445c52e1-a691-522e-b966-52c21b891721]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:

vpc_id = "spx-445c52e1-a691-522e-b966-52c21b891721"
```

Et en regardant dans la console Agora Calycé, on peut voir le VPC qui a été créé :  
![Projects list](./images/tf-vpc-created.png)

Si vous souhaitez supprimer ce test, c'est possible avec la commande `terraform destroy -auto-approve`.
