
# 1. Prise en main ESX

## Accès à l’ESXi

<details>
<summary>Installez openvpn via <a href="https://openvpn.net/community-downloads/" target="_blank">ce lien</a> , et choisissez un fichier en fonction de votre OS </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/ab592e47-3afc-4604-ab1b-85dc6c6902a9">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/c213db1e-929c-40dd-a440-b5031fbd58bc">

</details>

<details>
<summary>dans la barre de taches, clic droit sur le logo et importer le fichier de config "hyp03.ovpn" (téléchargeable via <a href="https://ephec-my.sharepoint.com/:u:/g/personal/he202066_students_ephec_be/Ecqs0IWOhIhDm3MMxR9Dzn4BMk8clex3E5Uvpp5Sfbvn9Q?e=JAjHDE" target="_blank"> ce lien</a> )</summary>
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


<details>
<summary> Dans la console de la machine, entrer F2 pour accéder à son menu de configuration et modifier son adresse IP en 172.31.203.32  </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/7a105653-ccec-4248-bb03-90d9bbb62306">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/e149c57c-3853-4541-93f3-80e7d5496232">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/25b206c1-a19a-401f-ae09-59245aae5ffe">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/32050bc7-d497-4422-8052-4ba9772323f0">
</details>



<details>
<summary> Se rendre sur l'url https://172.31.203.32/ pour acceder à l'interface ESXi  </summary>
<img src="https://user-images.githubusercontent.com/93054207/275498284-45813e1d-92c9-4128-80c0-de420f4c7696.png">
</details>

<details>
<summary> S'authentifier sur l'ESXi  </summary>
</details>



## Modifier l'hostname et l'iqn
<details>
<summary> Activer le service **TSM-SSH** puis se connecter en ssh au serveur. 

Dans la console, inscrire `esxcli system hostname set --host=esx321`

Si pas d'erreur, inscrire `escli isci adapter set -A vmgba64 -n iqn.1998-01.com.vmware:esx321:1013172761:64` </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/cdf2b9b9-dd45-4f14-9ecd-7f179ea45b77">
</details>


## Configuration réseau de l’ESXi

<details>
<summary> Cliquer sur mise en réseau -> VMs et modifier l'ID du vlan par 232   </summary>
<img src="https://user-images.githubusercontent.com/93054207/275498907-53aa21e1-fe33-49f0-89c6-cda17b02c875.png">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/ce0ea02b-4750-4bb3-b0f0-39aa0e28c233">
</details>

<details>
<summary> Toujours dans l'onglet mise en réseau, cliquer sur NIC VMkernel et modifier les paramètres de vmk2: 

adresse IPv4: 10.0.3.32

masque: 255.255.255.0  
</summary>
<img src="https://user-images.githubusercontent.com/93054207/275499823-7d4b5319-0445-4233-b3ea-1a95d2895db9.png">
<img src="https://user-images.githubusercontent.com/93054207/275501340-9018f4c2-c2a6-427a-b40a-53fd40243a33.png">
</details>



## Configuration du stockage distant

<details>
<summary> Se rendre dans stockage-> adaptateurs, cliquer sur vmhba64 et puis configuer iSCSI

Configurer l'authentification CHAP avec comme nom 32 et le mot de passe donné.
</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/4794805d-8f82-41f3-97b0-dd66feb8289f">
</details>

<details>
<summary> Dans cibles dynamiques, ajouter une cible avec comme adresse 10.0.3.1</summary>
<img src="https://user-images.githubusercontent.com/93054207/276939570-40079ff5-8a9d-4288-9085-dcddd500cd63.png">
(Il est possible que les entrées dans cibles statique n'apparaissent pas directement)
</details>


<details>
<summary> Si tout a bien fonctionné, ceci apparaitra dans Stockage->périphérique</summary>
<img src="https://user-images.githubusercontent.com/93054207/277146026-2b1541ee-3593-4638-88c7-fc8daf3d646f.png">
</details>

<details>
<summary> Aller dans Stockage-> banques de données->Creer une nouvelle banque de donnée

Selectioner le périphérique TrueNAS, le reste des paramètres reste par défaut
</summary>
<img src="https://user-images.githubusercontent.com/93054207/277146055-2d55e023-fd78-41ca-a690-c2104fed4b27.png">
<img src="https://user-images.githubusercontent.com/93054207/277146066-3e537f7f-9c6c-4369-8fdb-4808a16a5ee5.png">
</details>



# 2. Installation d'un windows serveur

## Créer la VM  

<details>
<summary> -Cliquez sur  "Créer/Enregistrer une VM"  </summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/c6cdee11-e1c2-4b7f-9f64-e8d31ab2d32e">
</details>

<details>
<summary>-Appuyez sur "Créer une machine virtuelle"  + suivant :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/f1a64da7-7114-4b66-be6f-6ba7381782e0">
</details>


<details>
<summary>-Choisissez un nom à votre VM ex: "Windows_server_1" +  "Windows" + (`Microsoft Windows Server 2022(64bits)`) + "suivant" :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/7edfda53-001f-41f6-afda-714a3ce98208">
</details>


<details>
<summary>-Sélectionnez la banque de données "Datastore" + suivant :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/4c64122d-780b-4d1a-8d33-5380717684ea">
</details>


<details>
<summary>-Indiquez les configurations de la VM souhaitées ( ex :  2048Mo de RAM , 50Go de ROM)  et choisissez dans "provisionnement du disque"  l’option " A provisionnement dynamique"  :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/5201d0cc-7dc7-4078-87c9-552b352e1131">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/0487bcf0-e830-435a-b36e-3f1702f6d1f5">
</details>


<details>
<summary>-Dans  "lecteur de CD/DVD 1"  choisissez  "Fichier ISO banque de données"  puis  "parcourir"  pour indiquer l’emplacement de l’ISO  (disponible  dans le datastore ISO (fichier SERVER_EVAL_x64FRE_en-us.iso) +   "SELECTIONNER"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/656cfb5f-bdc5-4119-b9fb-cc22d49e221a">
</details>

 
<details>
<summary>-Vous voyez maintenant le résumé des configurations choisies, si tout est correct cliquez sur  "Terminer"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/72b0d255-84ef-4e8a-b4f2-183a1a0af7e2">
</details>

<details>
<summary>-La VM s'affiche dans l'onglet "Machines virtuelles"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/8548acc1-1232-492d-8ca1-ed5e0e49bec6">
</details>

<details>
<summary> Démarrer la machine et séléctionner le menu "EFI VMWare Virtual SATA CDROM Drive </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/87414ee7-2b47-48e2-98b1-8c22ce882173">
</details>

<details>
<summary> Commencer l'installation comme suit </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/8fd6a24c-53dd-4a35-984a-033dbbaf7377">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/3d52f8ef-5fd0-4984-a058-4aa43dbe6c17">
<img src="https://user-images.githubusercontent.com/93054207/277903692-efd6e4a8-0c18-41c2-ae23-99760e557835.png">
</details>

<details>
<summary> Selectionner le type d'installation "Custom" </summary>
<img src="https://user-images.githubusercontent.com/93054207/277903812-d33240ad-6550-409a-99f2-70684596ba32.png">
</details>

<details>
<summary> Installer l'OS sur le disque Drive 0 de 50Go </summary>
<img src="https://user-images.githubusercontent.com/93054207/277904052-363af159-8500-41b6-b876-26e5b44fbcd6.png">
</details>







## Configurer la VM en Windows Serveur


### Installetion de "VMware tools"

<details>
<summary>-Appuyez sur "options" ,"SE invité" puis "Install Vmware tools"   </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/0a7d3478-8dc3-4c33-a120-1253fc0c2ab4">
</details>

<details>
<summary>-Il y a de fortes chances que ça marche pas quand vous voulez déverrouiller votre machine Windows(CTRL+ALT+DELETE), pour résoudre ce problème il faut changer la "console" par défaut en cliquant sur "root@172.31.203.32" + "paramètres" + "console" + "console par défaut" + "VMware Remote Console" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/96a37e26-d742-493b-bc23-5c81ec69b16d">
</details>

<details>
<summary>-Cliquez sur "DVD Drive (D:) Vmware Tools" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/c3a6db6c-b2dc-4bda-94d1-3923fc364725">
</details>

<details>
<summary>-Double cliquez sur "setup 64" pour l'exécuter + "suivant" + choisir l'option "typique" + suivant + "installer" + "terminer" + "oui" pour redémarrer la machine </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/06f23649-2f0e-4e3e-a142-508623cba8ef">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/88c005e8-e99d-47a9-9ede-1ed00687889e">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/a126dc97-87e4-4db9-9b5c-f0e4ff574670">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/baafbe67-6144-4739-aac8-116ffe8adb8a">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/8b611ab5-7151-4158-a698-b321411e1294">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/5f8a1f8c-6173-4415-9724-62b322b74c01">
</details>

<details>
<summary>-Cliquez sur "configure this local server"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/7a0c3e81-959a-4366-acae-5b5ccc07b210">
</details>

### changer le nom de la machine
<details>
<summary>-Pour changer le nom de la machine appuyez sur le nom qui est à côté de "computer name"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/7d661b87-8a73-41ce-b49e-54447327350b">
</details>

<details>
<summary>-Donnez un nom à votre  machine exemple: "Server321" + "ok"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/aeb07c0d-475c-44bf-8969-92b62efea798">
</details>
<details>
<summary>-Le nom de la  machine a été changé avec succès </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/ccc40446-fe81-4531-9b10-b6834a7973a9">
</details>

### changer le fuseau horaire
<details>
<summary>-Appuyez sur le texte qui est à côté de "time zone" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/e0696f21-b958-4b4c-82c9-3bc292474e02">
</details>

<details>
<summary>-Cliquez sur  "change time zone" + choisissez votre fuseau horaire + "ok"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/ebe98c7e-e709-4606-a861-c46f87ae4bb9">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/222cfc24-f090-4987-94b2-a63f2550ee12">
</details>

<details>
<summary>-Il est possible que l'heure ne soit pas bonne, si c'est le cas vous pouvez le changer manuellement en appuyant sur "change date and time" + défibissez l'heure + "ok" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/f9e29cb6-1ebf-4e0c-8733-2fefe99d0d8d">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/963a9a3b-909d-457f-8dd5-7083c0215da5">
</details>


### Attribuer une adresse IP au serveur
<details>
<summary>-Appuyez sur le texte qui est à côté de "Ethernet()" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/39df2bed-f931-4eb6-98a5-3ed6a621cdc9">
</details>
<details>
<summary>-Faîtes un clic droit sur  "Ethernet()" puis cliquez sur "Properties"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/c126ae7b-f40c-415e-82fa-3503657549a5">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/7a9fda70-be52-4142-9816-0be7c91cfbfa">

</details>
<details>
<summary>-Double cliquez sur  "Internet Protocol Version 4 (TCP/IPv4)" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/a0237007-9e3f-4de1-8498-4ac5ec5d17d3">
</details>
<details>
<summary>-cochez l'option  "Use the following IP address" + encodez l'adresse IP et le masque(dans notre cas : 172.31.232.1/24)</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/eb58306c-e66d-47cc-ace7-4ff66b69d760">
</details>
<details>
<summary>-cochez l'option  "Use the following DNS Server addresses" + encodez l'adresse IP du  serveur DNS((dans notre cas : 172.31.232.1(notre serveur Windows) et 8.8.8.8 comme alternatif) + "ok"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/85001213-2fa8-48dc-8980-c6113aaa1160">
</details>

### Configuration des  "features" et des rôles que votre serveur va tenir


<details>
<summary>-"next" +"role-based or feature-based installation" + next + "select server from pool" + "server321" + next </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/ebc8f146-2da2-4f23-80d7-908bdb0779e4">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/268862c5-3ba3-4319-ac56-55d8f71665d0">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/268862c5-3ba3-4319-ac56-55d8f71665d0">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/7be1d69e-57a0-4eef-b8ed-cec531106161">
</details>
<details>
<summary>-cochez la case "Active Directory Domain Service" + "Add features", puis "DHCP Server" + "Add features", et finalement "DNS Server" + "Add features"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/f4cfd4ad-953c-481a-9acb-eb2c24b64f79">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/925ebc92-aa78-4f08-bd7f-1a7e4056cdc0">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/9be3ede5-181f-47d2-9330-9fb4b307131f">
</details>
<details>
<summary>-Si "File and Storage Services" n'est pas cochée il faut la cocher + "next"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/40d5102b-fa77-426a-881a-a868bcee18b2">
</details>
<details>
<summary>- "next" + "next" + "next" + "next" + "install"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/f5b99f24-51f1-496a-a23f-2fc5b044b7b5">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/c0cb2bb1-2ce8-49f1-9ea1-82d8b5343d36">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/b5e591d2-3649-4ac7-9adf-4a8e5171aac8">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/4bcac433-9539-4795-add4-a1bc24575a75">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/fbc5da69-da5b-4d7f-ab76-621d88539384">
</details>
<details>
<summary>-Quand l'installation est terminée appuyer sur  "close"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/ab5f11b3-3d62-469b-aeec-2c85d44381d5">
</details>

### Promouvoir votre serveur en tant que Domain Controller
<details>
<summary>-Cliquez sur le petit drapeau dans la barre en haut puis sur "Promote this server to a domain controller"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/c74d2e0e-7aa5-442e-88e9-39edc035af1b">
</details>
<details>
<summary>-Cochez l'option "Add a new forest" , spécifiez un nom (exemple "groupe32.lab") + "Next"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/047b84c2-727d-4a07-82e3-156f2c95ca5c">
</details>
<details>
<summary>-Choisissez "Windows Server 2016" comme "Forest functional level" et "Domain functional level" + cochez "Domain Name System(DNS) server" et "Global Catalog(GC)"+ définissez un mot de passe pour le (DSRM) + "Next"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/bdc24b26-a602-4790-b595-847f370f6af5">
</details>

<details>
<summary>-Ne Cochez pas l'option "Create Domain Delegation" + "Next" + "Next"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/f66084b0-eef6-42c3-8acb-9d52f8512b5a">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/19a0cd76-e667-4251-80ed-78f2795fe645">
</details>
<details>
<summary>-Laissez les chemins par défaut + "Next" + "Next" + "Install"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/eb118711-5344-479a-a608-edd2fa7d209e">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/7b5bad47-3ce4-4480-a4fe-33b7581ae42a">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/72b78377-f173-47c6-8b0a-db6beabd7332">
</details>
<details>
<summary>-Le serveur va se redémarrer pour appliquer les changement</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/334a13a3-2087-4b53-bbfc-451cd9b7b642">
</details>

### Vérification de l'installation
<details>
<summary>-Vérifiez l’installation avec la commandes “dcdiag”</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/531a0002-4dc1-43f1-ac36-69a65402f474">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/f87db77e-57df-486a-84f7-f79a6e2733b7">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/e0c929bb-6f82-4c97-a209-5330832f9026">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/6e4f0b3e-6ee0-429f-895e-ece8a296e3fd">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/d50fb8f2-d3db-4bcf-91b4-f410f320bba6">
</details>
<details>
<summary>-Vérifiez aussi l’installation avec la commandes  “dcdiag /test:DNS”</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/5b813343-3f34-4792-8af1-b1c4fd925717">
</details>



# 3. Créer des VM 

## Créer la VM de monitoring

<details>
<summary> -Vu que l'iso de l'Ubuntu est sans GUI et qu'il y a des problèmes d'installation lors de l'utilisation de l'iso du CentOS dèjà existant dans la banque de données "ISO", on va mettre un nouvel ISO d'ubuntu dans le datastore "ISO", pour le faire : allez dans l'onglet "Stockage" puis "ISO" puis "Explorateur de banque de données", sélectionnez "ISO", ensuite "Télécharger" et spécifier l'ISO à "importer"("ubuntu-22.04.3-desktop-amd64.iso" accessible via <a href="https://www.ubuntu-fr.org/download/" target="_blank" >ce lien</a>)  </summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/4cdd2e1a-8c1b-415a-991b-3adc3742db88">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/9ca50bc2-ebd4-45ce-a271-290f3c60b794">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/184c5142-2e97-405b-a0a9-489f5d9e0e91">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/092777a6-4038-40c9-a4ea-f750b45c628b">
</details>

<details>
<summary> -Attendez que le chargement arrive à 100% pour passer à la suite sans problèmes </summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/9165f7a0-294c-4de9-80f4-b4a75fb1675c">
</details>

<details>
<summary> -Cliquez sur  "Créer/Enregistrer une VM" (dans la section "Machines virtuelles") </summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/1b708b6a-af35-4a86-a35a-4a0fe05f2e36">
</details>

<details>
<summary>-Appuyez sur "Créer une machine virtuelle"  + suivant :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/a04c0c62-f7ba-4c2f-878f-5e224228f1de">
</details>


<details>
<summary>-Choisissez un nom à votre VM ex: "Ubuntu_monitoring" +  "Linux" + "Ununtu Linux(64bits)" + "suivant" :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/7c7e3bbc-f2e9-4fe8-9369-2973294c9932">
</details>


<details>
<summary>-Sélectionnez la banque de données "Datastore" + suivant :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/fcd153c4-0c0e-448b-8ca4-cb53fd959ce7">
</details>


<details>
<summary>-Indiquez les configurations de la VM souhaitées ( ex :  2048Mo de RAM , 50Go de ROM)  et choisissez dans "provisionnement du disque"  l’option " A provisionnement dynamique"  :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/f54a0f62-cac6-4f7b-a165-88af5e4a487f">

</details>


<details>
<summary>-Dans  "lecteur de CD/DVD 1"  choisissez  "Fichier ISO banque de données"  puis  "parcourir"  pour indiquer l’emplacement de l’ISO  (disponible  dans le datastore ISO (fichier ubuntu-22.04.3-live-server-amd-64.iso) +   "SELECTIONNER"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/a6b89ef3-e55e-4b1c-9d29-26c07f1619ca">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/42257411-d36e-4b99-bf47-3c2227e8695a">
</details>

 
<details>
<summary>-Vous voyez maintenant le résumé des configurations choisies, si tout est correct cliquez sur  "Terminer"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/22f1d04a-9fe3-4db9-9555-3b7f1e21faf5">
</details>

<details>
<summary>-La VM s'affiche dans l'onglet "Machines virtuelles"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/e67a0030-12fe-41f3-ba35-2e113049d478">
</details>

<details>
<summary>-Allumer la machine "ubuntu_monitoring" en appuyant sur "mettre sous tension</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/4580d81d-d14f-4f57-ad6e-74f4e67d800b">
</details>

<details>
<summary>-Choisissez votre langue(exemple:français") et cliquez sur "Installer ubuntu"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/fa3ac5dc-029b-4261-9a28-e291b4c98b9a">
</details>

<details>
<summary>-Choisissez votre disposition du clavier + "continuer"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/ee8ca520-dc68-4ce2-8f80-4eee22b29c0b">
</details>

<details>
<summary>-Cochez les options suivantes "Installation normale", "Télécharger les mises à jour pendant l'installation d'ubuntu"(si vous avez accès à internet) et "Installer un logiciel tiers pour le matériel graphique et Wi-Fi et des formats de média supplémentaires" + "continuer"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/84aaad57-92a2-425a-ad32-adc4386cd25a">
</details>

<details>
<summary>-Cochez l'option "Effacer le disque et installer Ubuntu" + "installer maintenant" + "continuer"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/73222f92-367d-48a2-aaf3-c12cdb92078d">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/8e041bd5-132b-430c-a380-345eec0a4178">
</details>

<details>
<summary>-Indiquez votre "zone géographique" (exemple: "Bruxelles") + "continuer"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/c8396db4-9cbd-421a-9a79-391ea547f43d">
</details>

<details>
<summary>-Entrez votre nom, le nom de votre machine, un nom d'utilisateur et un mot de passe + "continuer"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/252b7b8c-88c1-4c55-9817-8a0820d947df">
</details>

<details>
<summary>-Attendez que l'installation se termine et redémarrez votre machine en appuyant sur  "Redémarrer maintenant"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/4caa93ab-0c36-4bea-8455-3001ce4629bf">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/404fece4-466b-4545-be28-9296c952f083">
</details>

<details>
<summary>-Installez VMware tools en suivant les étapes suivantes: "actions" + "SE invité" + "Installer VMware Tools"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/ed8e084b-bc1f-4cd5-87bf-325ecb9818bc">
</details>
<details>
<summary>-Allez sur votre "gestionnaire de fichier" choisissez "VMware Tools"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/736bd83d-0603-4472-8282-5a747368649e">
</details>
<details>
<summary>-Extrayez l'archive "VMwareTools-10.3.25-20206839.tar.gz" en appuyant sur "ouvrir avec gestionnaire d'archives" , une nouvelle fenêtre va apparaître, cliquez sur extraire et choisissez un endroit où l'extraire(dans notre cas nous avons choisi "téléchargements" </summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/0fc64396-5978-4cad-8854-dc5aa5de6f44">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/af5b5c06-c984-492f-aa24-358b8f32ec64">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/5c3feb65-716c-4f1a-bf2a-1f4d1d3fa497">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/bcd4db87-e09d-4fc3-be74-91b11d9c18e5">
</details>
<details>
<summary>-Ouvrer un terminal quand vous êtes dans le dossier "vmware-tools-distrib" (le résultat de l'extraction de l'archive), et tapez la commande " sudo ./vmware-install.py" + "yes" + "Enter" + "Enter" + "Enter"+ "Enter"+ "Enter"+ "Enter"+ "Enter" +"yes"+ "Enter"+ "yes"+ "yes" </summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/181e96d2-3656-4463-972c-d120a58cad47">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/b2f69b96-86c2-4a85-89ae-be58be98148f">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/b14476f6-1394-4f4b-a663-d302489af0a8">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/46203aed-a4a5-4b3e-a10f-449a947a59a2">
</details>

## Créer la VM client

<details>
<summary> -Cliquez sur  "Créer/Enregistrer une VM"  </summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/e67a0030-12fe-41f3-ba35-2e113049d478">
</details>

<details>
<summary>-Appuyez sur "Créer une machine virtuelle"  + suivant :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/1594420b-5733-4afc-b73b-65409dd840f6">
</details>


<details>
<summary>-Choisissez un nom à votre VM ex: "Windows_poste_client" +  "Windows" + (`Microsoft Windows Server 2022(64bits)`) + "suivant" :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/c355f4f6-65d5-4496-9fb2-409a80d45ef7">
</details>


<details>
<summary>-Sélectionnez la banque de données "Datastore" + suivant :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/d2755dd1-9f0a-40dc-94ef-9f993e538316">
</details>


<details>
<summary>-Indiquez les configurations de la VM souhaitées ( ex :  2048Mo de RAM , 50Go de ROM)  et choisissez dans "provisionnement du disque"  l’option " A provisionnement dynamique"  :</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/f7e263f4-a7e7-4fdb-ade0-591fb4adfe35">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/0487bcf0-e830-435a-b36e-3f1702f6d1f5">
</details>


<details>
<summary>-Dans  "lecteur de CD/DVD 1"  choisissez  "Fichier ISO banque de données"  puis  "parcourir"  pour indiquer l’emplacement de l’ISO  (disponible  dans le datastore ISO (fichier SERVER_EVAL_x64FRE_en-us.iso) +   "SELECTIONNER"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/49a6a97b-c6cb-40b4-bf99-c2dbc3b956a6">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/b39e48b6-d556-4e49-bafd-d67d41e10e74">
</details>

 
<details>
<summary>-Vous voyez maintenant le résumé des configurations choisies, si tout est correct cliquez sur  "Terminer"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/8e4f7bbf-bb78-4d7e-999b-1c2b91584a60">
</details>

<details>
<summary>-La VM s'affiche dans l'onglet "Machines virtuelles"</summary>
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/7686a650-3642-435b-9988-aca8170e6f3d">
</details>








# Question à répondre

- 1 : Qu’est ce qu’une Organisational Unit (OU)? A quoi ça sert?

Il s'agit de "conteneurs administratifs" dans une active directory. Elle regroupe un ensemble de machine et/ou d'utilisateurs qui ont les mêmes besoins administratifs.


- 2 : Qu’est-ce qu’une GPO? A quoi ça sert?

GPO = Group Policy Object(EN)= Une stratégie de groupe (FR)

Une Group Policy object est un ensemble de règles et d'actions que l'on applique sur des machines, ce qui permet de rapidement et automatiquement configurer des postes utilisateurs par exemple. Cette configuration se fait sur deux niveau: niveau machine et niveau utilisateur.

Une policy niveau machine permet de configurer la machine Windows en elle-même. Les droits de l'utilisateurs, etc

Une policy niveau utilisateur permet de configurer l'environnement de l'utilisateur, comme imposer une image de fond d'écran sans que l'utilisateur puisse la modifier

Ces deux types de policy permettent d'homogénéiser un ensemble de machine qui doivent avoir le même rôle.
L'un des avantages majeur se trouve lors de l'ajout d'une nouvelle machine et d'un nouvel utilisateur dans le réseau. Une GPO permet alors d'immédiatement configurer la machine a partir d'un ensemble de paramètre fournis, ce qui permet de rendre le poste opérationnel plus rapidement et de manière plus fiable. En cas de besoin, il est très simple de changer la configuration fournie, ce qui est appliqué via une GPO n'est pas irréversible.










- 3 : Dans les User Groups, quelle est la différence entre un Security Group et un
Distribution group? Quels sont les scopes possible d’un Security Group et à quoi
correspond chaque scope?

Active Directory a deux types de groupes : 

         -Groupes de sécurité : utilisé pour affecter des autorisations à des ressources partagées.

	 -Groupes de distribution : utilisé pour créer des listes de distribution d’e-mails.

1)Groupes de sécurité
Les groupes de sécurité peuvent constituer un moyen efficace d’autoriser l’accès aux ressources de votre réseau. Grâce aux groupes de sécurité, vous pouvez :

	-Attribuer des droits de l’utilisateur à des groupes de sécurité dans AD DS(Active Directory Domain Services).
	-Attribuer des autorisations à des groupes de sécurité pour des ressources.

2)Groupes de distribution
Vous pouvez utiliser des groupes de distribution uniquement pour envoyer des e-mails à des collections d’utilisateurs à l’aide d’une application d’e-mail telle qu’Exchange Server. Les groupes de distribution ne sont pas activés pour la sécurité. Vous ne pouvez donc pas les inclure dans des listes DACL.