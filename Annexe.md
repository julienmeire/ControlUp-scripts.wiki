# Annexe 1
![home-tableau - Copie](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/17233298-3723-4751-b5e7-9cbb8f00d645)

# Annexe 2
![type-trigger](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/d413d2d8-0f13-4d29-aa11-ca5621610c2c)

# Annexe 3
![cible-trigger](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/fffac654-8c5f-49b5-adea-21e9f358c1d0)

# Annexe 4
![automa3](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/54e64f65-5363-4344-93b3-a6572a35c2b8)

# Annexe 5
![action-trigger (2)](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/a82a5979-a2ae-427a-ac61-4a7accf672b2)

# Annexe 6
![action-trigger](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/6c664c75-8956-46db-a76b-a448271c9320)

# Annexe 7
![tab5](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/077492e3-f1d9-443e-9458-a9ea8bccbe0f)

# Annexe 8
![tab](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/e697c76d-41c2-480f-a1d1-7cefa839fa1d)


# Annexe 9
![tab2](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/e48a3390-4bf6-4fb5-b466-64dca2ae934e)

# Annexe 10
![tab3](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/35fef84a-7dbc-44d6-a034-8065f3efca13)

# Annexe 11
![tab4](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/7f347933-6a0f-4c99-ab34-0c6bdefa1887)

# Annexe 12
![critere-trigger](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/5369b800-632f-4a21-ae6f-03624c6240bd)

# Annexe 13
![automa](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/6477f94f-24a6-4bbb-bfa0-93f58a572da2)

# Annexe 14
![automa2](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/8cf294b0-62dd-41f8-9225-d6a77856cca5)

# Annexe 15
![automa4](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/b74c365b-69b1-4a8c-988f-301e54baabf2)

# Annexe 16
![finaliser-script](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/621a1697-2a63-4ee4-b854-35719345c6bb)

# Annexe 17
![finaliser-script2](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/3c50dd5c-d56d-4800-82b5-cc07e44f672b)

# Annexe 18
```

# Récupère le nom de la machine hôte automatiquement
$ComputerName = $env:COMPUTERNAME

# Utilise Get-WmiObject pour récupérer les informations CPU et mémoire
$cpuUsage = (Get-WmiObject Win32_Processor).LoadPercentage
$memoryUsage = Get-WmiObject Win32_OperatingSystem | ForEach-Object {
    "{0:N2}" -f ((($_.TotalVisibleMemorySize - $_.FreePhysicalMemory) * 100) / $_.TotalVisibleMemorySize)
}

# Crée un tableau pour stocker les données
$results = @()

# Créer un objet personnalisé pour la machine avec ses données
$result = New-Object PSObject -Property @{
    ComputerName = $ComputerName
    CPUUsage = $cpuUsage
    MemoryUsage = $memoryUsage
}

# Ajoute l'objet au tableau
$results += $result

# Affiche les résultats dans la console
$results | Format-Table -AutoSize

try {
    # Tente d'enregistrer les résultats dans un fichier CSV
    $results | Export-Csv -Path "C:\Users\jme\Downloads\PhysicalMachineUsageReport.csv" -NoTypeInformation
    Write-Host "Les donnees ont ete enregistrees dans 'C:\Users\jme\Downloads\PhysicalMachineUsageReport.csv'"
} catch {
    # Affiche un message d'erreur si l'enregistrement échoue
    Write-Host "Erreur lors de l'enregistrement des donnees : $_"
}

```
https://github.com/julienmeire/ControlUp-scripts/tree/master/check-utilisation-CPU-et-memoire-physique


# Annexe 19
```

function Get-ComputerSID {
    try {
        $computerSID = (Get-WmiObject Win32_ComputerSystemProduct).IdentifyingNumber
        if (-not $computerSID) {
            throw "SID de l'ordinateur non trouve"
        }
        return $computerSID
    } catch {
        Write-Host "Erreur lors de la recuperation du SID de l'ordinateur : $_"
    }
}

function Get-DomainSID {
    try {
        # Tente d'importer le module Active Directory
        Import-Module ActiveDirectory -ErrorAction Stop
        $domainSID = (Get-ADDomain).DomainSID
        if (-not $domainSID) {
            throw "SID de domaine non trouve"
        }
        return $domainSID
    } catch {
        Write-Host "Erreur lors de la recuperation du SID de domaine : $_"
    }
}

# Appel des fonctions et affichage des résultats
$computerSID = Get-ComputerSID
$domainSID = Get-DomainSID

Write-Host "SID de l'ordinateur: $computerSID"
Write-Host "SID de l'objet de domaine utilise par l'Active Directory: $domainSID"

```
https://github.com/julienmeire/ControlUp-scripts/tree/master/obtient-SID-machine-et-domaine

#  Annexe 20

```

# Script PowerShell avancé pour scanner le matériel et détecter les problèmes

# Vérifie si le script est exécuté avec des privilèges d'administrateur
if (-NOT ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole] "Administrator"))
{
    Write-Warning "Vous devez exécuter ce script en tant qu'administrateur."
    break
}

# Fonction pour vérifier l'état des périphériques
function Check-DeviceStatus {
    $devices = Get-WmiObject Win32_PnPEntity
    foreach ($device in $devices) {
        if ($device.ConfigManagerErrorCode -ne 0) {
            Write-Host "Probleme detecte: $($device.Name) - Code d'erreur: $($device.ConfigManagerErrorCode)" -ForegroundColor Red
        }
    }
}

# Vérifier la santé du disque dur
function Check-DiskHealth {
    $disks = Get-WmiObject Win32_DiskDrive
    foreach ($disk in $disks) {
        $status = $disk.Status
        if ($status -ne "OK") {
            Write-Host "Alerte disque dur: $($disk.Model) - Statut: $status" -ForegroundColor Red
        } else {
            Write-Host "Disque dur en bonne sante: $($disk.Model) - Statut: $status" -ForegroundColor Green
        }
    }
}

# Vérifier la connectivité réseau
function Check-NetworkStatus {
    $networkCards = Get-WmiObject Win32_NetworkAdapterConfiguration | Where-Object {$_.IPEnabled -eq $true}
    foreach ($card in $networkCards) {
        if ($card.IPAddress -eq $null) {
            Write-Host "Problème reseau detecte sur: $($card.Description)" -ForegroundColor Red
        } else {
            Write-Host "Connexion reseau active sur: $($card.Description)" -ForegroundColor Green
        }
    }
}

# Vérification du CPU et de la mémoire pour les performances
function Check-SystemPerformance {
    $cpuLoad = Get-WmiObject Win32_Processor
    $totalMemory = Get-WmiObject Win32_ComputerSystem
    $availableMemory = Get-WmiObject Win32_OperatingSystem
    $cpuUsage = ($cpuLoad.LoadPercentage)
    $freeMemory = [math]::Round($availableMemory.FreePhysicalMemory / 1MB, 2)
    $totalMem = [math]::Round($totalMemory.TotalPhysicalMemory / 1GB, 2)

    Write-Host "Utilisation du CPU: $cpuUsage%"
    Write-Host "Memoire Totale: $totalMem GB - Memoire Disponible: $freeMemory MB"
}

# Exécution des vérifications
Write-Host "Debut de l'analyse du materiel et detection des problemes..."
Check-DeviceStatus
Check-DiskHealth
Check-NetworkStatus
Check-SystemPerformance

```
https://github.com/julienmeire/ControlUp-scripts/tree/master/check-sante-machine

# Annexe 21
![sante2](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/f91f0c91-1b80-413c-a662-0b29dd9171cf)

# Annexe 22
```
# Affichage des informations système
Write-Output "System: $($env:COMPUTERNAME)"
Write-Output "Date/Time: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')"

# Récupération des profils utilisateur avec des SID spécifiques et calcul de leur taille totale
$AllUserProfiles = Get-CimInstance Win32_UserProfile |
    Where-Object { $_.SID -like 'S-1-5-21-*' -and $_.Special -eq $false } |
    Select-Object LocalPath, SID, @{
        Name="TotalSize"
        Expression={
            (Get-ChildItem $_.LocalPath -Recurse -File -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum
        }
    }

# Tri des profils par taille décroissante
$SortedProfiles = $AllUserProfiles | Sort-Object TotalSize -Descending

# Affichage des résultats
$SortedProfiles | ForEach-Object {
    $userSize = if ($_.TotalSize) { "{0:N2} MB" -f ($_.TotalSize / 1MB) } else { "0 MB" }
    Write-Output "Profile SID: $($_.SID), Path: $($_.LocalPath), Total Size: $userSize"
}

Write-Output "Tâche exécutée"
```
https://github.com/julienmeire/ControlUp-scripts/blob/master/calcul-taille-profil/calcul-taille-profil.ps1

# Annexe 23
```

# Vérifie et met à jour PowerShellGet
Write-Host "Vérification et mise à jour de PowerShellGet..."
Install-PackageProvider -Name NuGet -Force
Install-Module -Name PowerShellGet -Force
Import-Module -Name PowerShellGet -Force

# Installe VMware PowerCLI pour tous les utilisateurs
Write-Host "Installation de VMware PowerCLI..."
Install-Module -Name VMware.PowerCLI -Scope AllUsers -AllowClobber -Force

# Configure VMware PowerCLI
Write-Host "Configuration de VMware PowerCLI..."
$AllUsersProfile = [System.Environment]::GetFolderPath('CommonApplicationData') + "\VMware\PowerCLI\PowerCLIConfiguration.ps1"
$scriptContent = @'
# Désactive le message de bienvenue
Set-PowerCLIConfiguration -Scope AllUsers -ParticipateInCEIP $false -Confirm:$false
Set-PowerCLIConfiguration -Scope AllUsers -InvalidCertificateAction Ignore -Confirm:$false
'@
# Vérifie que le dossier existe
$scriptDir = Split-Path -Path $AllUsersProfile -Parent
If (-Not (Test-Path -Path $scriptDir)) {
    New-Item -ItemType Directory -Path $scriptDir -Force
}
Set-Content -Path $AllUsersProfile -Value $scriptContent -Force

# Vérifie que l'installation s'est éffectuée correctement
If (Get-Module -ListAvailable -Name VMware.PowerCLI) {
    Write-Host "VMware PowerCLI a été installé avec succès."
} Else {
    Write-Host "L'installation de VMware PowerCLI a échoué."
}

```
https://github.com/julienmeire/ControlUp-scripts/tree/master/installe-PowerCLI

# Annexe 24
```

param(
    [string]$source = "ControlUpAgent",  
    [int]$eventID = 5001,                
    [string]$eventType = "Information", 
    [string]$logName = "Application",  
    [string]$message = "Ceci est un test d'événement généré par ControlUp Agent." 
)

# Convertit le type d'événement en type Enum approprié
$eventLogType = [System.Diagnostics.EventLogEntryType]::Information
switch ($eventType) {
    "Information" { $eventLogType = [System.Diagnostics.EventLogEntryType]::Information }
    "Warning"     { $eventLogType = [System.Diagnostics.EventLogEntryType]::Warning }
    "Error"       { $eventLogType = [System.Diagnostics.EventLogEntryType]::Error }
}

# Vérifie si la source de l'événement existe déjà, sinon la crée
if (-not [System.Diagnostics.EventLog]::SourceExists($source)) {
    [System.Diagnostics.EventLog]::CreateEventSource($source, $logName)
}

# Écriture de l'événement dans le journal
try {
    Write-EventLog -LogName $logName -Source $source -EventId $eventID -EntryType $eventLogType -Message $message
    Write-Host "Événement ajouté avec succès."
} catch {
    Write-Host "Erreur lors de l'ajout de l'événement : $_"
}

```
https://github.com/julienmeire/ControlUp-scripts/tree/master/test-%C3%A9v%C3%A8nement

# Annexe 25
```

param(
    [string]$server,
    [string]$user,
    [string]$password
)

# Importe le module VMware PowerCLI
if (-not (Get-Module -ListAvailable -Name VMware.PowerCLI)) {
    Install-Module -Name VMware.PowerCLI -Scope CurrentUser -AllowClobber -Force
}

# Tentative de connexion à l'hôte ESXi
try {
    $connection = Connect-VIServer -Server $server -User $user -Password $password -ErrorAction Stop
} catch {
    Write-Error "Erreur lors de la connexion à l'hôte ESXi: $_"
    exit
}

# Définis les durées d'inactivité maximales
$tempsVeilleMax = New-TimeSpan -Minutes 20
$tempsInactiviteMax = New-TimeSpan -Minutes 15

# Récupère toutes les VMs sur l'hôte ESXi
try {
    $vms = Get-VM -ErrorAction Stop
} catch {
    Write-Error "Erreur lors de la récupération des VMs: $_"
    Disconnect-VIServer -Server $server -Confirm:$false
    exit
}

foreach ($vm in $vms) {
    try {
        # Vérifie si la VM est en état suspendu
        if ($vm.PowerState -eq "Suspended") {
            $info = Get-VMQuestion -VM $vm
            $tempsVeille = [DateTime]::Now - $info.CreatedTime

            if ($tempsVeille -ge $tempsVeilleMax) {
                Stop-VM -VM $vm -Kill -Confirm:$false -ErrorAction Stop
                Write-Host "La VM $($vm.Name) a été forcée à s'arrêter car elle était en veille depuis plus de 20 minutes."
            }
        }
        # Vérifie si la VM est allumée mais inactive
        elseif ($vm.PowerState -eq "PoweredOn") {
            $stats = Get-Stat -Entity $vm -Stat "cpu.usage.average" -MaxSamples 1 -Realtime -ErrorAction SilentlyContinue
            if ($stats.Value -eq 0) {
                $lastActiveTime = $stats.Timestamp
                $tempsInactivite = [DateTime]::Now - $lastActiveTime

                if ($tempsInactivite -ge $tempsInactiviteMax) {
                    Suspend-VM -VM $vm -Confirm:$false -ErrorAction Stop
                    Write-Host "La VM $($vm.Name) a été mise en veille car aucune activité n'a été détectée depuis plus de 15 minutes."
                }
            }
        }
    } catch {
        Write-Warning "Une erreur est survenue lors du traitement de la VM $($vm.Name): $_"
    }
}

# Déconnexion du serveur
Disconnect-VIServer -Server $server -Confirm:$false

```
https://github.com/julienmeire/ControlUp-scripts/tree/master/mise-hors-tension-vm

# Annexe 26
```

param(
    [int]$Pid,
    [int]$limitMB
)

$limit = $limitMB * 1MB

# Tente d'obtenir le processus
$process = Get-Process -Id $Pid -ErrorAction Stop

#définit une classe statique pour accéder aux API de Windows et implémente une méthode pour définir la taille de l'ensemble de travail
Add-Type -TypeDefinition @"
using System;
using System.Runtime.InteropServices;

public static class NativeMethods {
    [DllImport("kernel32.dll", SetLastError=true)]
    public static extern bool SetProcessWorkingSize(IntPtr hProcess, IntPtr minSize, IntPtr maxSize, int flags);
}
"@

# Tente de définir la taille maximale de la mémoire accordée au processus
if (-not [NativeMethods]::SetProcessWorkingSize($process.Handle, [IntPtr]::Zero, [IntPtr]$limit, 0x00000001)) {
    throw "Échec pour attribuer au Pid $Pid la taille d'utilisation de la mémoire de $maxWorkingSetMB MB."
}
else{
Write-Host "Le Pid $Pid est limité maintenant limité à $maxWorkingSetMB MB de mémoire."
}

```
https://github.com/julienmeire/ControlUp-scripts/tree/master/limitation-memoire-processus

# Annexe 27
```

param(
    [string]$vmName,
    [string]$hoteEsxi,
    [string]$destinationEsxi,
    [string]$vCenter,
    [string]$user,
    [string]$credentials
)

# Importe le module VMware PowerCLI
Import-Module VMware.PowerCLI

# Configure les options de connexion pour éviter les avertissements de certificat
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false

# Connexion au vCenter
try {
    $connection = Connect-VIServer -Server $vCenter -User $user -Password $credentials -ErrorAction Stop
    Write-Output "Connexion réussie au vCenter '$vCenter'."
} catch {
    Write-Output "Erreur de connexion au vCenter '$vCenter': $($_.Exception.Message)"
    exit
}

# Récupère l'objet VM
$vm = Get-VM -Name $vmName
if (-not $vm) {
    Write-Output "VM '$vmName' non trouvée. Vérifiez le nom et essayez à nouveau."
    Disconnect-VIServer -Server $vCenter -Confirm:$false
    exit
}

# Vérifie si l'hôte de destination existe
$destinationHost = Get-VMHost -Name $destinationEsxi
if (-not $destinationHost) {
    Write-Output "Hôte ESXi de destination '$destinationEsxi' non trouvé. Vérifiez le nom et essayez à nouveau."
    Disconnect-VIServer -Server $vCenter -Confirm:$false
    exit
}

# Verifie que l esxi hote et destination sont differents
    If ($hoteEsxi -eq $destinationEsxi) {
        Write-Output "impossible de migrer sur le meme hote"
    }


# Vérifie si la VM et l'hôte de destination existent pour procéder à la migration
if ($vm -and $destinationHost) {
    try {
        Move-VM -VM $vm -Server $vCenter -Destination $destinationHost -ErrorAction Stop
        Write-Output "La VM '$vmName' a été migrée avec succès vers l'hôte '$destinationEsxi'"
    } catch {
        Write-Output "Erreur lors de la migration de la VM : $($_.Exception.Message)"
    }
} else {
    Write-Output "Échec de la migration : Vérifiez que le nom de la VM et l'hôte de destination sont corrects."
}

# Déconnexion du vCenter
Disconnect-VIServer -Server $vCenter -Confirm:$false

```
https://github.com/julienmeire/ControlUp-scripts/blob/master/migre-vm-autre-esxi/migre-vm-autre-esxi.ps1

# Annexe 28
![migr2](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/c9fbee75-fd64-4a85-b8ee-f57b163288b1)

 # Annexe 29
![migr4](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/d8d49467-bb13-4a1a-9948-2e552bc48d28)

# Annexe 30
```

$vCenter = "fqdn"
$user = "tonuser"
$password = "mdpici!"

try {
    $connection = Connect-VIServer -Server $vCenter -User $user -Password $password -ErrorAction Stop
    Write-Host "Connecte avec succes au vCenter: $vCenter"
} catch {
    Write-Error "Erreur lors de la connexion au vCenter: $_"
    exit
}

# Récupérer les informations des ESXi dans le cluster "HA et DRS" et exclure l'esxi 004
$clusterName = "Cluster HA & DRS"
try {
    $cluster = Get-Cluster -Name $clusterName -ErrorAction Stop
    $hosts = Get-VMHost -Location $cluster -ErrorAction Stop | Where-Object { $_.Name -ne 'nexis-esxi-004.wavre.nexis.be' }
    Write-Host "Informations recuperees pour le cluster: $clusterName"
} catch {
    Write-Error "Erreur lors de la recuperation des informations du cluster: $_"
    Disconnect-VIServer -Server $vCenter -Confirm:$false
    exit
}

# Calculer la moyenne des charges de CPU sur tous les ESXi et identifier les hôtes au-dessus de la moyenne
$hostCpuLoads = @{}
$totalCpuUsage = 0
$hostCount = 0

foreach ($vmhost in $hosts) {
    try {
        # Récupérer tous les échantillons disponibles pour les dernières 5 minutes
        $cpuUsages = Get-Stat -Entity $vmhost -Stat cpu.usage.average -Start (Get-Date).AddMinutes(-5) -Finish (Get-Date) -ErrorAction Stop

        # Calculer la moyenne des valeurs de CPU usage
        $cpuUsageTotal = 0
        $countSamples = 0
        foreach ($sample in $cpuUsages) {
            $cpuUsageTotal += $sample.Value
            $countSamples++
        }

        if ($countSamples -gt 0) {
            $cpuUsageAverage = $cpuUsageTotal / $countSamples
            $hostCpuLoads.Add($vmhost.Name, $cpuUsageAverage)
            $totalCpuUsage += $cpuUsageAverage
            $hostCount++
        }
    } catch {
        Write-Error "Erreur lors de la recuperation de la moyenne de la charge CPU pour $($vmhost.Name): $_"
    }
}

if ($hostCount -gt 0) {
    $averageCpuUsage = $totalCpuUsage / $hostCount
    Write-Host "Moyenne des charges CPU pour tous les ESXi : $averageCpuUsage%"
    
    # Identifier les hôtes avec une charge CPU supérieure à la moyenne
    foreach ($hostName in $hostCpuLoads.Keys) {
        if ($hostCpuLoads[$hostName] -gt $averageCpuUsage) {
            Write-Host "$hostName a une charge CPU superieure à la moyenne : $($hostCpuLoads[$hostName])%"
        }
    }
} else {
    Write-Error "Aucune moyenne de charge CPU recuperee, arret du script."
    Disconnect-VIServer -Server $vCenter -Confirm:$false
    exit
}

# Trouver l'ESXi avec la charge CPU la plus faible
$minLoadHost = $hostCpuLoads.GetEnumerator() | Sort-Object Value | Select-Object -First 1
Write-Host "L'ESXi avec la plus petite charge : $($minLoadHost.Name), avec une charge de : $($minLoadHost.Value)%"

# Identifier les hôtes ayant une charge CPU supérieure à la moyenne
$highLoadHosts = $hostCpuLoads.Keys | Where-Object { $hostCpuLoads[$_] -gt ($averageCpuUsage * 1.03)}

foreach ($vmhost in $highLoadHosts) {
    Write-Host "esxi au dessus de la moyenne : $vmhost"
}

function Get-VMCpuUsage {
    param (
        [VMware.VimAutomation.ViCore.Types.V1.Inventory.VirtualMachine]$VM
    )
    try {
        # Récupérer les statistiques de CPU pour les dernières 24 heures
        $cpuStats = Get-Stat -Entity $VM -Stat cpu.usage.average -Start (Get-Date).AddMinutes(-5) -Finish (Get-Date) -MaxSamples 1 -ErrorAction Stop
        if ($cpuStats) {
            $cpuUsage = ($cpuStats | Measure-Object -Property Value -Average).Average
            return $cpuUsage
        } else {
            Write-Error "Aucune donnee de statistique CPU trouvee pour la VM: $($VM.Name)"
            return $null
        }
    } catch {
        Write-Error "Erreur lors de la recuperation des statistiques CPU pour la VM: $($VM.Name), $_"
        return $null
    }
}

foreach ($hostName in $highLoadHosts) {
    # Récupérer les VMs à migrer de cet hôte
    $vmsToMigrate = Get-VM -Location $hostName | Where-Object { $_.Name -like "Nexis-XD-T*" }
    foreach ($vm in $vmsToMigrate) {
        Write-Host "VM a migrer de l'hote $hostName : $($vm.Name)"
    }


    # Vérification si aucune VM n'a été trouvée pour cet hôte
    if ($vmsToMigrate.Count -eq 0) {
        Write-Host "Aucune VM correspondant aux criteres n a ete trouvee sur l'hôte $hostName."
    }

    $hostCpuCapacity = $hostCpuLoads[$hostName]

      
        foreach ($vm in $vmsToMigrate) {
            $vmCpuUsage = Get-VMCpuUsage -VM $vm
            $vmCpuShare = [math]::Round(($vmCpuUsage / $hostCpuCapacity), 3)
                
            Write-Host "La VM : $($vm.Name) consomme : $vmCpuShare% de l'hote $hostName"
                
            if ($minLoadHost) {
                Move-VM -VM $vm -Destination $($minLoadHost.Name)
                Write-Host "Migrating $($vm.Name) from $hostName to $($minLoadHost.Name)"
                $vmsToMigrate = $vmsToMigrate | Where-Object { $_.Id -ne $vm.Id }
                # Mettre à jour les charges estimées
                $hostCpuLoads[$hostName] -= $vmCpuUsage
                $hostCpuLoads[$minLoadHost] += $vmCpuUsage
            } else {
                Write-Host "Aucun hote disponible pour la migration"
            }
        }
    }

```
https://github.com/julienmeire/ControlUp-scripts/tree/master/equilibrage-nombre-vdi

# Annexe 31
![commande](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/0e1bcaed-da2b-4f34-87ad-ef13b622d78c)

# Annexe 32
![demo2](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/63663255-358d-4dcb-8fd6-aa4b37ac2abf)

# Annexe 33
![demo3](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/957a0604-e323-4272-b709-b1e7ffbb010b)

# Annexe 34
![enrich](https://github.com/julienmeire/ControlUp-scripts/assets/71373002/df46aaab-eeb7-4945-b05c-b76ad681c158)

