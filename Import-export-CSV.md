# Import & export CSV

## Importer des employés

**Utilisateurs → Importer CSV.** Deux sources :

### Depuis Active Directory (PowerShell)
Exportez vos comptes AD, puis importez le fichier obtenu :
```powershell
Get-ADUser -Filter * -Properties GivenName,Surname,EmailAddress,TelephoneNumber,Department,Title,Enabled |
  Select-Object GivenName,Surname,EmailAddress,TelephoneNumber,Department,Title,Enabled |
  Export-Csv -Path "C:\users_export.csv" -NoTypeInformation -Encoding UTF8
```
> Astuce : `-Filter {Enabled -eq $true}` pour n'exporter que les comptes actifs.

### CSV manuel (générique)
Colonnes attendues :
```
Prenom,Nom,Email,Telephone,Departement,Poste,Actif
Jean,Dupont,jean.dupont@entreprise.fr,0601020304,Informatique,Administrateur,1
```
- Les **départements** sont créés automatiquement s'ils n'existent pas.
- L'import est rattaché au **client actif**.
- Un **modèle** téléchargeable est proposé dans la fenêtre d'import.

## Exporter

- **Parc informatique → Export** : liste des postes en CSV.
- **Utilisateurs** : export de la liste des employés.

Les exports respectent le **client actif** et conviennent pour archivage ou réimport.
