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
<br><br>

<details>
<summary>Allez dans le site web de votre machine, et allez dans l'onglet 'Storage'. Cliquez sur 'Nouvelle banque de données'". Appuyez sur la première option ->  Cliquez sur 'suivant'. Choisissez un nom pour votre disque et puis cliquez sur 'suivant' jusqu'à la fin. Pour cliquer sur 'Terminer'</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/16b27425-2f82-4eb3-965c-937b94c30182">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/93911d48-b82f-4d1d-81b3-8abb0000e63e">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/4907a84a-66ff-4454-bea1-d2549ccc339d">

</details>

<br><br>

<details>
<summary> Attention : Vous aurez un message en vous indiquant que le contenu du disque que vous avez selectionné sera éffacé. Veuillez faire attention à choisir le disque de 48Gb que vous avez créé.</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/92795126/6ee656fc-37e4-4375-acb8-6a63ebc02735")>

</details>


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


# 5. Déplacer le client dans une VLAN


# 6. Déplacer le serveur web dans l'autre VLAN
