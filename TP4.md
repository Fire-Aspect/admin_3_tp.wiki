
|Auteurs|
|---|
|Lucas Pironet|
|Mounir Jebbari|
|Antoine Moens Pennewaert|
|Carlos Antonio Iglesias Garcia|


# 1)File sharing

Il faut d'abord creer le dossier à être partagé, comme un dossier normal



<details>
<summary>Dans le server manager, selectionner "file and storage devices", puis "Shares". Dans cette fenetre, faire un clic droit->create new share</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/77dd82e2-c6e5-4ec8-bd88-8933a14e4d2d">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/26132a15-1003-4644-a682-2f330f887226">
</details>



<details>
<summary>Options de création: Quick, Selectionner le chemin du dossier à partager, puis donner un nom au partage</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/11c3ece7-87c0-4ede-9465-5d7f329413f6">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/27821653-262c-45d5-82b8-1e2653e61db3">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/de890083-dfdc-47eb-a28c-8e97638b3090">
</details>

<details>
<summary>Pour les permissions, sélectionner tout sauf full control, car il faut que les utilisateurs puissent modifier les fichiers</summary>

<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/33052d24-c27e-4473-9196-34bc6ee04e25">
</details>

<details>
<summary>Pour déterminer les utilisateurs autorisés, cliquer sur "Select a principal" et entrer le nom du groupe qui aura acces</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/8b874c91-67b2-42cc-bcd3-4672f3958e7c">
</details>

<details>
<summary>Confirmer et creer</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/c058ec25-beaa-4df2-af36-7ef81695f853">
</details>




## GPO

<details>
<summary>Creer une nouvelle GPO</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/f7cc5904-30a5-4814-85b8-0757b516c20b">
</details>

<details>
<summary>Aller dans User Configuration->Preferences->Windows Settings->Drive Maps</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/d60655ba-7e21-4e4f-ba5a-704d74f66d21">
</details>



<details>
<summary>Dans cette fenetre, creer un nouveau Mapped Drive</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/3ac90157-6eb7-49aa-a025-1a6b4f12bb7e">
</details>

ça marche t'as vu

![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/1525aae6-45a1-4995-8862-e5d1a0dde365)

->étapes suivantes a determiner

# 2)Exécution automatique du script
# 3)Aller plus loin
**_Lorsque vous définissez les droits NTFS sur un dossier ou un fichier, il est possible_**
**_de donner des accès en lecture seule, en lecture et écriture ainsi qu’un ‘full access’._**
**_Quelle est la différence entre ces trois niveaux de privilèges?_**


Autorisation NTFS sur les dossiers | Possibilités offertes à l'utilisateur
--------------------------------- | -------------------------------------
Lecture  | Afficher les fichiers et les sous-dossiers contenus dans le dossier ainsi que les attributs, l'appropriation et les autorisations associés au dossier
Ecriture | Créer des fichier et sous-dossiers dans le dossier, modifier les attributs du dossier et afficher l'appropriation et les autorisations associées au dossier
Contrôle total | Modifier les autorisations, prendre possession d'un dossier, supprimer des sous-dossiers et des fichiers et effectuer les opérations permises par toutes les autres autorisations NTFS sur les dossiers

Autorisation NTFS sur les fichiers | Possibilités offertes à l'utilisateur
--------------------------------- | -------------------------------------
Lecture  | Afficher le fichier et afficher les attributs, l'appropriation et les autorisations associés au fichier
Ecriture | Remplacer le fichier, modifier les attributs du fichier et afficher l'appropriation et les autorisations associées au ficheir
Contrôle total | Modifier les autorisations, prendre possession d'un fichier et effectuer les opérations permises par toutes les autres autorisations NTFS sur les fichiers


_**Il est possible de paramètrer le partage de fichiers au travers de l’explorateur de**_
_**fichier Windows ou du gestionnaire de serveur. Quel est la différence entre ces deux**_
_**méthodes? **_

L'Explorateur de fichiers Windows offre une approche conviviale et rapide pour partager des fichiers, idéale pour des configurations simples où la gestion avancée n'est pas nécessaire. En revanche, le Gestionnaire de serveur propose une interface centralisée, permettant aux administrateurs une gestion fine et avancée des partages, incluant des options telles que la configuration des autorisations NTFS, des quotas de fichiers, et d'autres paramètres sophistiqués. Le choix entre les deux dépend du niveau de contrôle requis dans un environnement Windows Server, adaptant ainsi la méthode de partage à la complexité des besoins spécifiques.


début tp4





![image]()
![image]()

![image]()
![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/4cc5669b-6707-4854-bb12-5f1493e5e3b0)
![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/308637e4-66bf-4d0e-bae5-6ad2d799d13a)
![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/135b73d0-2931-48b4-aaf3-4ac68094051b)
![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/7e68e006-7023-4dee-9de7-d8f2d3025f15)
![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/ff014395-8812-40ae-be1c-83c343bb7949)
![image](https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/9eb66398-4fc7-48b2-bf0d-dac6651a33a4)

