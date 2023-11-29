# Gestion de l'AD avec une console ADUC

|Auteurs|
|---|
|Lucas Pironet|
|Mounir Jebbari|
|Antoine Moens Pennewaert|
|Carlos Antonio Iglesias Garcia|

<details>
<summary></summary>
<img src="">
</details>

<details>
<summary>Connectez-vous sur l'interface server manager du serveur windows</summary>
<img src="https://user-images.githubusercontent.com/93054207/280001021-db346fa9-557e-4140-b63d-e30c47c59186.png">
</details>

<details>
<summary>Dans "tools", selectionez "Active Directory Users and Computers", cette fenêtre est l'ADUC et est le principal outil de gestion de l'active directory</summary>
<img src="https://user-images.githubusercontent.com/114408499/280001651-7730798c-3e3e-4b05-9144-42f73883c119.png">
<img src="https://user-images.githubusercontent.com/114408499/280001846-ce3c182b-dcad-4659-838c-8b0a1343980b.png">
</details>

<details>
<summary>Creer 3 nouvelles Organisational Units: OU_utilisateurs, OU_ordinateurs et OU_groupes</summary>
<img src="https://user-images.githubusercontent.com/114408499/280002203-24369ab3-d02b-43f6-963f-e16eca5ee403.png">
<img src="https://user-images.githubusercontent.com/114408499/280002420-de3e4100-2492-4146-bca4-0addcb7135b0.png">
<img src="https://user-images.githubusercontent.com/114408499/280002740-cbcb3be3-eed3-45b3-90a5-bbec17ea51e2.png">
</details>

<details>
<summary>Dans OU_utilisateurs, creer un nouvel User</summary>
<img src="https://user-images.githubusercontent.com/114408499/280003298-e3a241db-46d6-44f5-9be8-c475e2b40a4d.png">
<img src="https://user-images.githubusercontent.com/114408499/280003855-15b2dd45-c527-456c-8d60-2f758e6476a3.png">
</details>

<details>
<summary>Dans OU_groupes, creer un nouveau groupe local "étudiant" de type sécurité</summary>
<img src="https://user-images.githubusercontent.com/114408499/280004303-e32cee63-2b2d-4c22-93c2-0578862666bf.png">
<img src="https://user-images.githubusercontent.com/114408499/280005880-d31916da-e7c2-4c18-8b9b-8604779d64c8.png">
</details>

<details>
<summary>Dans OU_utilisateurs, clic droit sur l'utilisateur créé précédemment et ajoutez-le au groupe étudiant.

Pour cela, assurez-vous que la case "Groups" est séléctionée dans le menu "object types"

Inscrivez ensuite le nom du groupe auquel vous voulez ajouter l'utilisateur et cliquez sur "Check Names". Le nom sera souligné s'il à bien été reconnu comme un groupe existant.

</summary>
<img src="https://user-images.githubusercontent.com/114408499/280007062-4d0b261a-50da-4fd7-a5b6-48c8b0745b81.png">
<img src="https://user-images.githubusercontent.com/114408499/280006864-13ff1e36-17b6-4a31-a4b9-774d6db75b4d.png">
</details>


<details>
<summary> **Dans la machine client** : Configurez l'adresse IP statique et inscrivez la machine serveur comme serveur dns</summary>
<img src="https://user-images.githubusercontent.com/114408499/280009346-2b8a6d02-8f52-4f5f-9e92-b1417ec2b7af.png">
</details>

<details>
<summary>Il vous faudra changer le domaine de la machine client pour qu'elle soit reconnue par le serveur, pour cela:

Accedez aux paramètres systèmes avancés

Dans la fenètre "system properties", vous pouvez changer le nom et domaine de la machine

</summary>
<img src="https://user-images.githubusercontent.com/114408499/280018466-356ddcd4-c1a5-4af5-a989-7a5a932326fd.png">
<img src="https://user-images.githubusercontent.com/114408499/280018573-ed856a66-472e-489b-b283-55c54ba6f63a.png">
<img src="https://user-images.githubusercontent.com/114408499/280019314-ce92b5aa-5af4-4e01-88ce-f7bc168a7c10.png">
</details>

<details>
<summary>Si tout a bien fonctionné, la machine apparaitra dans le dossier "Computers" de la console ADUC du serveur windows</summary>
<img src="https://user-images.githubusercontent.com/114408499/280019404-4dc34f98-3063-4fdc-b37d-12a1e6d0bb7f.png">
</details>

<details>
<summary>Vous pouvez alors la déplacer dans le dossier OU_ordinateurs</summary>
<img src="https://user-images.githubusercontent.com/114408499/280020224-921e3fa5-668e-4bb5-80bd-453873232f78.png">
</details>

<details>
<summary>Vous pouvez vérifier le bon fonctionnement de ces étapes en vous connectant sur la machine client avec les indentifiants et mdp de la machine serveur</summary>
<img src="https://user-images.githubusercontent.com/114408499/280024657-06d36d84-cabb-4a5d-9682-72c19aea2aa7.png">
</details>

# Gestion de domaine


## Controle a distance

<details>
<summary>Allez dans les option système et passer remote desktop en "on" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/05b9d350-dd90-4878-8a76-4dd86a90e618">
</details>

<details>
<summary> Dans la recherche Windows, entrez "gpedit.msc" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/af3dea46-f469-423e-be0f-2e8c1945e342">
</details>

<details>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/85269b0a-d8a3-4aa0-b9b8-15f141528449">
<summary> Allez dans computer Configuration->Administrative Template->Windows component-> Remote Desktop Services->Remote Destop Session Host->Connections-> puis faites un clic droit->edit sur Allow users to connect remotely by using Remote Desktop Services et passez le à "enable" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93054207/ee974704-70f1-4fe2-b024-4d9a2f4ca22a">
</details>

<details>
<summary> Pour tester si ça  marche, vous cherchez sur votre machine physique le programme "Connexion bureau à distance", vous le lancez, vous entrez l'adresse IP de la machine que vous voulez y vous connecter et le nom d'utilisateur + "Connexion" , vous entrez le mot de passe, s'il y a un problème de certificat vous appuyez sur "Non" pour continuer et puis normalement vous êtes connecté avec succès  </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/a125855d-c63c-4129-b06c-5f743a5a8c19">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/dcf63d84-7d7d-47ed-a843-adefe9ca2742">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/23ff13be-fdfc-488a-a14d-a201ce1dde32">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/1925336c-1b72-484f-9269-8d74d3d3b855">
</details>


## mettre en place une stratégie unifiée pour les paramètres NTP:
<details>
<summary>Cliquez sur "Tools" + "Group Policy Management" + "Group Policy Object" + clic droit sur "Default Domain Policy" et puis "edit"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/27612be0-b4e8-417a-820b-6f8757aa34e9">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/71f5cc1b-f5d6-4898-bb60-995afab059d9">
</details>

<details>
<summary>Cliquez sur  le dossier  "Windows Time Service" et puis "Time provider" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/022639fa-2025-4754-8281-a1a0cdd43098">
</details>

<details>
<summary>Appuyez sur "Enable Windows NTP Client" puis sur "Enabled" + "apply" + "ok" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/022639fa-2025-4754-8281-a1a0cdd43098">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/94ca293f-509f-4e83-874d-a4c2a62326d6">
</details>

<details>
<summary>Appuyez sur "Enable Windows NTP Server" puis sur "Enabled" +  "apply" + "ok" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/022639fa-2025-4754-8281-a1a0cdd43098">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/c2f06da5-3e65-434f-84f1-4c57436b7372">
</details>

<details>
<summary>Appuyez sur "Configure  Windows NTP client" puis sur "Enabled" +  "apply" + "ok" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/022639fa-2025-4754-8281-a1a0cdd43098">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/b192fa71-e574-411b-9ec1-f97e5b0431f9">
</details>

## mettre en place une politique de complexité de mots de passe
<details>
<summary>Cliquez sur "Tools" + "Group Policy Management" + "Group Policy Object" + clic droit sur "Default Domain Policy" et puis "edit"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/27612be0-b4e8-417a-820b-6f8757aa34e9">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/71f5cc1b-f5d6-4898-bb60-995afab059d9">
</details>

<details>
<summary>choisissez "Password Policy" qui se trouve dans "Computer configuration" > "Policies" > "Windows settings" > "Security settings" > "Account policies"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/05ed7754-0814-4178-9ff1-64e0ab39df99">
</details>
<details>
<summary>Puis nous pouvons changer beaucoup de règles, par exemple la longueur minimale du mot de passe qu'on va la définir à 9 caractères: pour cela il faut cliquer sur "Minimum Password Length" , choisir 9 et cliquer sur "apply" + "ok" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/05ed7754-0814-4178-9ff1-64e0ab39df99">
<br>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/761ffbb8-19c9-433e-879d-11b87809fc26">
</details>
<details>
<summary>Exécutez la commande : `gpupdate /force`  pour forcer la mise à jour des GPO sur le serveur </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/a982ea45-a6b5-491e-abab-63cc33e0ac8d">
</details>




# Scripting

## 1.Création des  comptes utilisateurs Active Directory sur base d'un CSV

```

Import-Module activedirectory
$csvPath = "C:\Users\Administrator\Desktop\newUsers.csv"
$users = Import-csv $csvPath

foreach ($user in $users) { 
    $uname = $user.userName 
    $password = $user.password 
    $fname = $user.firstName 
    $lname = $user.lastName 
    $OU = $user.ou 

    if (Get-ADUser -Filter {SamAccountName -eq $uname}) {
        Write-Warning "A user account with username $uname already exists"
    }
    else {
        New-ADUser `
            -Name "$fname $lname" `
            -SamAccountName $uname `
            -UserPrincipalName "$uname@groupe32.lab" `
            -GivenName $fname `
            -Surname $lname `
            -Enabled $True `
            -DisplayName "$lname, $fname" `
            -Path $OU `
            -AccountPassword (ConvertTo-SecureString $password -AsPlainText -Force) `
            -ChangePasswordAtLogon $false `
            -PasswordNeverExpire $True
    }
}


```

Exemple du fichier CSV utilisé (newUsers.csv)

```
userName,password,firstName,lastName,ou

Johnny, nouveauMdp1!, Johnny, Hallyday, "OU=OU_utilisateurs, DC=groupe32, DC=lab"
```
Pour exécuter ce script il faut se déplacer au répertoire où se trouve le script avec la commande `cd` par exemple `cd C:\Users\Administrator\Desktop` et puis exécuter le script en utilisant la commande `.\script1.ps1`. Si ça ne marche pas exécutez la commande suivante `Set-ExecutionPolicy RemoteSigned` pour configurer la politique d'exécution pour les scripts.

## 2.Désactivation des comptes utilisateurs AD sur base d'un CSV

```

Import-Module ActiveDirectory

if ($args.Count -eq 0) {
    Write-Host "Veuillez fournir le chemin du fichier CSV en tant qu'argument."
    exit 1
}

$csvFilePath = $args[0]

if (-not (Test-Path $csvFilePath)) {
    Write-Host "Le fichier CSV '$csvFilePath' n'existe pas."
    exit 1
}

# Ajouter une validation supplémentaire du fichier CSV ici si nécessaire

try {
    $users = Import-Csv $csvFilePath
} catch {
    Write-Host "Erreur lors de la lecture du fichier CSV : $($_.Exception.Message)"
    exit 1
}

foreach ($user in $users) {
    $uname = $user.userName

    try {
        $existingUser = Get-ADUser -Filter {SamAccountName -eq $uname} -ErrorAction Stop
    } catch {
        Write-Host "Erreur lors de la recherche du compte utilisateur '$uname' : $($_.Exception.Message)"
        continue
    }

    if (-not $existingUser.Enabled) {
        Write-Host "Le compte utilisateur '$uname' est déjà désactivé."
        continue  # Passer au prochain utilisateur
    }

    try {
        Disable-ADAccount -Identity $uname -ErrorAction Stop
        Write-Host "Le compte utilisateur '$uname' a été désactivé avec succès."
    } catch {
        Write-Host "Erreur lors de la désactivation du compte utilisateur '$uname' : $($_.Exception.Message)"
    }
}


```
Exemple du fichier CSV utilisé (qu'on passe comme paramètre lors de l'exécution du script):
```
userName
Johnny
```

Pour exécuter ce script: il faut se déplacer au répertoire où se trouve le script avec la commande `cd` par exemple `cd C:\Users\Administrator\Desktop` et puis exécuter le script en utilisant la commande `.\script2.ps1 disableUsers.csv`. (on passe le fichier CSV en paramètre)
## 3. Débloquer facilement le compte d’un utilisateur ayant dépassé le nombre de tentatives de login erroné
```
Import-Module ActiveDirectory

$uname = Read-Host "Nom à débloquer"

function Handle-Error {
    param(
        [string]$errorMessage
    )
    Write-Host "Erreur : $errorMessage" -ForegroundColor Red
}

try {
    Unlock-ADAccount -Identity $uname -ErrorAction Stop
    Write-Host "Le compte $uname a été débloqué avec succès." -ForegroundColor Green
}
catch {
    $errorDetails = $_.Exception.Message
    Handle-Error "Une erreur s'est produite : $errorDetails"
}


```
Pour exécuter ce script il faut se déplacer au répertoire où se trouve le script avec la commande `cd` par exemple `cd C:\Users\Administrator\Desktop` et puis exécuter le script en utilisant la commande `.\script3.ps1`. Le script va demander un nom d'utilisateur à débloquer, on écrit le nom et  on appuie sur `Enter`

## 4.Modification  des informations sur des comptes utilisateur AD sur base d'un CSV

```
Import-Module ActiveDirectory

$users = Import-csv $args[0]

foreach ($user in $users){

    $uname = $user.userName

    Set-ADUser -Identity $uname -Replace @{$user.property = $user.newValue}

} 

```
Exemple du fichier CSV utilisé (qu'on passe comme paramètre lors de l'exécution du script:
```
userName, property, newValue

Johnny, GiverName, David
```

Pour exécuter ce script: il faut se déplacer au répertoire où se trouve le script avec la commande cd par exemple cd C:\Users\Administrator\Desktop et puis exécuter le script en utilisant la commande .\script4.ps1 modifyInfoUsers.csv. (on passe le fichier CSV en paramètre)

Remarque: parmi les valeurs que "property" (dans le fichier CSV)  peut prendre nous citions:

`GivenName`: Prénom de l'utilisateur. <br>
`Surname`: Nom de famille de l'utilisateur.<br>
`Title`: Titre de l'utilisateur.<br>
`Department`: Département auquel l'utilisateur est associé.<br>
`Manager`: Gestionnaire de l'utilisateur.<br>
`Description`: Description de l'utilisateur.<br>
`Office`: Bureau de l'utilisateur.<br>
`EmailAddress`: Adresse e-mail de l'utilisateur.<br>
`Enabled`: Statut d'activation de l'utilisateur (true/false).<br>
`AccountExpirationDate`: Date d'expiration du compte de l'utilisateur.<br>
`PasswordNeverExpires`: Indique si le mot de passe de l'utilisateur expire (true/false).<br>
`UserPrincipalName`: Nom d'utilisateur principal de l'utilisateur. <br>
# Automatisation

Dans cette partie nous allons créer une tâche automatisée sur votre serveur pour que le script de création des utilisateurs tourne automatiquement toutes les heures. 

<details>
<summary>Cherchez dans la barre de recherche "Task Scheduler" puis appuyez sur " Task Scheduler (Local)" et sur "Create Basic Task"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/c584c052-358d-4d11-b528-902f9f1e9124">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/37c5f76d-8c25-44d1-bce8-49eafe6e3254">
</details>

<details>
<summary>Donnez un nom et une description de la tâche + "next"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/6ea3a208-99b8-4dd1-b36c-a7c0db669077">
</details>

<details>
<summary>Choisissez l'option "Daily" + "next" + la date d'aujourd'hui dans le champs "Start", "00:00:00" comme heure et "recur every 1 day" </summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/07d25ad7-b9de-4e73-96d4-85c441a2fa87">
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/be682493-5710-420b-8459-7f49631245c5">
</details>
<details>
<summary>Cochez l'option "start a program", dans "Program/script" entrez le chemin complet vers l'exe de powershell, et dans a case "Add arguments(optional) entrez le chemin vers le script entre guillemets + "next" + "finish"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/114408499/ba8dd6f4-1451-43e2-99fd-de158eb5de1f">
</details>
<details>
<summary>Puis il faut faire un "edit" de la tâche et dans "advanced settings" il faut choisir "1 hour" dans "repeat task every " et "indefinitely" dans "for a duration of" + "ok"</summary>
<img src="https://github.com/Fire-Aspect/admin_3_tp/assets/93075494/0ec57d19-a05f-47b5-bf0b-2f59a755ce72">
</details>




