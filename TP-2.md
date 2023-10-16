
# 1. Prise en main ESX

## Accès à l’ESXi

## Configuration réseau de l’ESXi

## Configuration du stockage distant

# 2. Installation d'un windows serveur

## Créer la VM  

## Configurer la VM en Windows Serveur

# 3. Créer des VM 

## Créer la VM client

## Créer la VM de monitoring

<details>
<summary>installer openvpn</summary>
</details>

<details>
<summary>dans la barre de taches, clic droit sur le logo et importer le fichier de config "students.ovpn"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/c449237a-7e69-4d9e-9de2-c169ed8ba5ec">
</details>
<details>
<summary>Se connecter avec son identifiant ephec (HExxxxxx) et mot de passe donné par les profs</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/2cf87a65-0133-4c1b-b30f-106815407ca7">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/e9058dd7-4633-453c-a81f-35bce638c154">
</details>



<details>
<summary>Aller sur https://hyp-03.lssystem.be et se connecter avec les mêmes identifiants</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/7845ac2a-18de-4d7b-b90d-fbdc8fd7884b">
</details>


<details>
<summary>Démarer la machine 4321 </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/b501f883-e174-4375-8dd8-e6a17d67da41">
</details>


![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/7a105653-ccec-4248-bb03-90d9bbb62306)
![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/e149c57c-3853-4541-93f3-80e7d5496232)
![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/25b206c1-a19a-401f-ae09-59245aae5ffe)
![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/32050bc7-d497-4422-8052-4ba9772323f0)



# Question à répondre

- 1 : Qu’est ce qu’une Organisational Unit (OU)? A quoi ça sert?

Il s'agit de "conteneurs administratifs" dans une active directory. Elle regroupe un ensemble de machine et/ou d'utilisateurs qui ont les mêmes besoins administratifs.


- 2 : Qu’est-ce qu’une GPO? A quoi ça sert?

Une Group Policy object est un ensemble de règles et d'actions que l'on applique sur des machines, ce qui permet de rapidement et automatiquement configurer des postes utilisateurs par exemple. Cette configuration se fait sur deux niveau: niveau machine et niveau utilisateur.

Une policy niveau machine permet de configurer Windows en lui-même

Une policy niveau utilisateur permet de configurer l'environnement de l'utilisateur

- 3 : Dans les User Groups, quelle est la différence entre un Security Group et un
Distribution group? Quels sont les scopes possible d’un Security Group et à quoi
correspond chaque scope?