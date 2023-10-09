# Schéma de l'infrastructure 
![Schéma infrastructure admin 3](https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/f5453b37-bb46-4535-9a45-3f1bcf86a438)

# Schéma réseau
![Schéma réseau](https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/c6aaa24c-d854-432a-8438-667424f420c0)




# 1. Installer un hyperviseur vmware ESXi dans une VM sur votre machine locale

<details>
<summary>Ouvrez VMWare et allez sur "File -> New Virtual Machine" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/e89f6922-d363-45e6-b0a6-3b3123d427f1">

</details>

<details>
<summary>Choisissez votre image ESXi dans l'emplacement de votre disque</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/16244f38-d737-4dbd-a1fc-195957144a0e">

</details>

<details>
<summary>Spécifier la taille du disque de votre machine virtuelle. Assurez vous de choisir l'option 'Store virtual disk as a single file' et cliquez sur 'Next'</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/a19059a5-bf00-4428-94bc-7d7106f52a9c">

</details>

<details>
<summary>Finalisez l'installation en cliquant sur 'Finish' </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/afef0412-1221-4655-98fc-31e4bdaabb1d">

</details>

<details>
<summary>La machine virtuelle va se démarrer. Appuyez sur 'Enter' pour continuer, puis F11 pour accepter les termes et conditions </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/fbc802b7-f982-4208-b1b6-71d0e4d699a0">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/3debfb67-fc2d-4236-944b-b90b2b77dc41">

</details>

<details>
<summary>Ensuite selectionnez le disque d'installation, appuyez sur 'Enter'. Puis veuillez choisir le bon clavier</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/98c6853a-9c02-4ba8-afbc-0622bc3a2eb5">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/299909b6-e455-4a1e-a5e6-961791093cae">

</details>

<details>
<summary>Choisissez un mot de passe pour l'utilisateur 'root', appuyez sur 'Enter'. Ensuite appuyez F11 pour démarrer l'installation <br>
    Quand c'est fait, Appuyez sur 'Enter' pour redémarrer la machine virtuelle.
</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/5ca294f1-7e0a-4de7-b3e4-e509317b40c0">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/02aaeb5c-fc71-4f22-9197-c0310be5ead5">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/06a53886-f6b2-4845-839f-e2fc7d303b55">

</details>

<details>
<summary>Quand la machine a fini de démarrer, vous aurez une adresse IP qu'il faudra taper dans la barre de recherche de votre navigateur. Tapez vos identifiants et vous aurez accès à l'interface de votre machine ESXi</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/ab5dba8f-b7fd-4071-95d0-fb94d1cf55f1">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/f230d135-25d6-4f3f-a360-21bea28470e6">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/aa20768a-d109-4137-9380-59c071e0e472">

</details>



# 2. Installer sur cet hyperviseur trois VMs centos 7 (ou autre). 

### Etape supplementaire pour l'installation des machines virtuelles dans ESXi:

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

***


### Attention
<details>
<summary> 
 Vous aurez un message en vous indiquant que le contenu du disque que vous avez selectionné sera éffacé. Veuillez faire attention à choisir le disque de 48Gb que vous avez créé.**
</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/6ee656fc-37e4-4375-acb8-6a63ebc02735")>

</details>

***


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

# 3. Configurez le vswitch de l'hyperviseur afin d’avoir deux VLANs


<details>
<summary>Aller dans l'onglet mise en réseau, ajouter un groupe de ports, leur donner comme nom Vlan10 et Vlan20, avec comme ID 10 et 20</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/563fe202-0dc7-4333-af0b-e70079764b62">
</details>

<details>
<summary>Aller dans les parametres de la VM client et modifier "adaptateur réseau 1" afin d'y selectioner Vlan10 </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/563fe202-0dc7-4333-af0b-e70079764b62">
</details>

Faire la même chose avec la VM serveur, en selectionant Vlan20

# 4. Configurer le routeur pour router entre les 2 VLANS

<details>
<summary>Aller dans les parametres de la 3e VM, qui servira de routeur et ajouter deux adaptateurs réseau, un pour vlan 10, un pour vlan 20</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/add52242-33ef-45f2-81b4-f46da85d43db">
</details>


<details>
<summary>Entrer dans la VM routeur et éditer le fichier /etc/sysctl.conf, normalement celui-ci ne contiend que des commentaires. Y inscrire: net.ipv4.ip_forward = 1</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/c71eef5a-c7bf-403d-84c4-e24b3099d7be">
</details>



<details>
<summary>Confirmer la modification avec sysctl -p /etc/sysctl.conf </summary>
</details>

Enfin redémarrer le routeur avec: service network restart


# 5. Déplacer les machines dans leurs VLAN respectives

Après avoir configurer le routeur pour faire communiquer les deux VLAN entre elles et vers l'extérieur, nous allons donc mettre les machines dans leurs VLAN respectives.

<details>
<summary>Rendez-vous dans le menu "Mise en réseau" sur la gauche pour créer les groupes de ports (VLANs)</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/90ec60af-bb46-4e63-be72-50e632dd6a7e">
</details>

<details>
<summary>Cliquez sur "Ajouter un groupe de port". Ensuite nommez votre groupe de ports (VLAN) et indiquez l'ID de celui-ci, c'est ce qui permet de les différenciés car l'ID de chaque VLAN serra vue comme une sorte de tag dans les communications du sous-réseau (réseau qui comprend le client, le routeur et le serveur)

Faites cette manipulation affin d'obtenir deux groupes de ports avec des ID et noms différent (VLAN).
</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/f359de97-d3cf-4f9a-a22e-06340b54ca7a">
</details>

<details>
<summary>Maintenant que les VLANS ont été crées ils faut bien y mettre des machines.

Rendez-vous dans le menu "Machines virtuelles", là faite un clic droit sur la machine client et aller dans le sous-menu "modifier les paramètres".
</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/3459e718-bd95-4511-9a62-dbbf76b01d10">
</details>

<details>
<summary>Descendez jusque "Adaptateur réseau 1" et dans le menu déroulant sélectionnez "Client" car on veut mettre la machine client dans la VLAN "Client". 

Faites la même manipulation avec la machine serveur en la mettant dans le VLAN serveur.

Et voilà vos machines sont dans leurs VLAN respectives. Vous êtes finalement prêt !
</summary>
<img src="
https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/c4a60012-de8e-4a7c-a32f-25fc440976d5">
</details>


