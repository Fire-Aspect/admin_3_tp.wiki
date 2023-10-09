Etape supplementaire pour l'installation des machines virtuelles dans ESXi:

<details>
<summary>Allez dans 'Settings' de votre machine ESXi. Dans 'Hardware' cliquez sur 'Add'.<br> Ici, vous allez ajouter un disque dur (Hard Disk). </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/7e171d91-4bcb-4f96-a581-007c78af6842">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/db00c963-c3cc-41e2-9e63-ecd7b422db83">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/6e8492ba-e12b-44de-b47b-a458c0145a8a">

</details>

<details>
<summary>Sélectionnez les options par défaut dans la configuration : Disk Type -> SCSI -> 'Next' -> Create a new virtual disk -> 'Next' -> Taille : 48 GB -> 'Next'. <br> Vous pouvez choisir un nom pour le disque que vous venez de créer. Redémarrer la machine. </summary>
1. <img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/45e58f49-e829-420e-81a5-3174f89baea7"><br>

2. <img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/a522c44e-f0b5-45cf-974b-bbc29b8fdb02"><br>

3. <img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/ec28d8ca-77e1-4b79-9787-ba474ff6195c"><br>

4.<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/e70b8068-cf5e-4d11-95d4-0e477b6ea2b9">

</details>

<details>
<summary>Allez dans le site web de votre machine, et allez dans l'onglet 'Storage'. Cliquez sur 'Nouvelle banque de données'". Appuyez sur la première option ->  Cliquez sur 'suivant'. Choisissez un nom pour votre disque et puis cliquez sur 'suivant' jusqu'à la fin. Pour cliquer sur 'Terminer'</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/16b27425-2f82-4eb3-965c-937b94c30182">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/93911d48-b82f-4d1d-81b3-8abb0000e63e">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/4907a84a-66ff-4454-bea1-d2549ccc339d">

</details>

<br><br>

<details>
<summary> 
!!! Attention : Vous aurez un message en vous indiquant que le contenu du disque que vous avez selectionné sera éffacé. Veuillez faire attention à choisir le disque de 48Gb que vous avez créé.
</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/6ee656fc-37e4-4375-acb8-6a63ebc02735")>

</details>

<details>
<summary> 
Cliquez sur 'Explorateur de banque de données -> Puis sur 'Télécharger' dans l'écran qui s'affiche -> Choisissez l'image pour votre machine virtuelle (CentOS 7 dans ce cas-ci).
</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/dc266bdb-57de-4aac-b8c1-14a68d810866">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/e4d6ae1d-03d3-426f-8981-4a720a139a2c">

</details>

<details>
<summary>Allez dans l'onglet 'Machines virtuelles' -> Cliquer sur 'Créer/Enregistrer une machine virtuelle'.<br> Veuillez choisir le premier choix 'Créer une machine virtuelle' -> Cliquer sur 'suivant'.</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/0148c735-550d-422e-9740-65f9232efb9c">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/8833fd64-e458-43ec-8ccd-bdeed02de8a0">

</details>

<details>
<summary>Vous devez choisir un nom et le système d'exploitation de votre image -> 'Suivant' -> Choisissez le disque dure que vous avez configuré dans l'étape supplémentaire (le disque dur de 48GB) -> 'Suivant'</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/353baad8-98e5-4495-a174-9868699dff53">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/0d5fc97b-6da3-4aae-b87c-5530b76bee3d">

</details>

<details>
<summary>Veuillez scroller en bas et cliquer sur Lecteur CD/DVD -> Veuillez choisir 'Fichier ISO banque de données'. Chercher l'image CentOS dans votre banque de données -> Cliquez sur 'Suivant' jusqu'à terminer la création de la nouvelle machine virtuelle</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/99403001-fe0d-4eec-975b-aa54337e3e2e">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/956db5b2-51a5-4c5f-abf1-2fd31fff2965">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/28c0d6ad-63b9-4aa6-bf74-12f958d71020">

</details>

<details>
<summary>Mettez sous tension la machine virtuelle. Cliquez sur 'Console' -> 'Ouvrir une console de navigateur.</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/f45f3c1f-265f-4fa5-a66a-65ed3ae0c66a">

</details>

<details>
<summary>Démarrer l'installation de l'image CentOS</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/b85e82da-81ed-4994-9b74-ff71c5418da8">

</details>

<details>
<summary>Scroller en bas, dans 'système', cliquez sur 'destination de l'installation'. Choisissez le disque local '16GiO'.</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/b081b0f7-fcf9-408a-9be8-64acec689fa6">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/81db0bc2-b6c9-4604-96a6-72f622d161e4">

</details>

<details>
<summary>Cliquez sur 'Nom d'hôte et réseau' et cochez la case pour activez l'adaptateur ethernet</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/b937532f-7b08-4e48-a3d3-bd6958955872">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/842f4f4b-edad-428a-b2fc-876c79c5bd33">

</details>

**Remarque : Il faut s'assurer de cochez cette case sans laquelle, vous n'aurez pas de connexion internet**

<details>
<summary>Démarrer l'installation. Choisissez un mot de passe pour l'utilisateur administrateur et, si vous avez besoin de l'utilisateur.</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/a90159ed-7da7-41af-97c3-098324cea2fd">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/fe66c865-5402-4531-a924-bd7636619649">

</details>

**Répétez ces étapes pour créer la machine serveur et la machine routeur**

## Pour chaque machine il faut installer les packages pour chaque poste.

**Client:**
Dans la ligne de commandes, installez les packages suivants:
- yum update
- yum install net-tools
- yum install bind-utils
- yum install traceroute
- yum install nano

**Serveur**:
- yum install httpd
Puis:
- systemctl start httpd
Pour démarrer le service