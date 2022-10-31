# Participer à l'effort de traduction
## Règles à suivre pour la traduction
Dans tous les objets laisser toujours la mention vers le livre officiel. 
Si le livre existe en français, c'est le titre français qui doit être référencer sinon le titre en anglais.

Evitez les descriptions trop précises des objets, car les traductions fr sont sous copyright. Les joueurs/MJs pourront toujours se référer au livre pour avoir plus d'informations.

## Transmettre les fichiers
Vous pouvez poster un message sur le discord de [LaFonderie](https://discord.com/channels/715943353409339425/722396272505389087). 
Je vous enverrais ensuite un message privé pour que vous me fassiez parvenir les fichiers des compendiums. Je les intègrerais ensuite au module.

Si vous avez une meilleur idée d'échange de fichier via un espace partagé, je suis preneur :)

## J'ai déjà traduit des compendiums
### Fournir directement les compendiums
1. Allez dans le répertoire Data\worlds\NomDuWorld\packs.
2. Trouvez le compendium que vous voulez envoyer.

Voir paragraphe **Transmettre les fichiers** pour transmettre votre fichier .db

### Fournir les compendiums exporter au format JSON à l'aide de Babele
Vous devez avoir le plugin Babele installé.
1. Télécharger le fichier [Compendiums.zip](https://github.com/Spocky69/StarWarsFFG-TraductionFrOggDude/blob/StoreOggDudeData/compendiums.zip)
2. Unzippez le fichiez compendiums.zip dans le dossier **Data** de **FoundryVTT**
3. Ouvrez ou créez votre world spécifique à la traduction
4. Allez dans **Paramètres->Configuration des options**, onglet **module**. 
5. Dans la partie Babele, tapez **compendiums **dans la partie **Translations Files Directory**
6. Relancez FoundryVTT
7. Copiez le compendium et renommez le en ajoutant -fr à la fin (exemple oggdude.Gear-fr). Le nom est important car c'est grâce au nom qu'il chargera le bon mapping d'export.
8. Cliquez sur votre compendium -fr.
9. Cliquez sur **Translation** dans le haut de la popup de votre compendium. Choisissez l'option Legacy (par défaut). cliquez sur **Export**.

Voir paragraphe **Transmettre les fichiers** pour transmettre le fichier .zip

## Je veux traduire des compendiums
Assurez vous d'être à jour du module de traduction pour ne pas traduire des données déjà traduite.
1. Télécharger le fichier [Compendiums.zip](https://github.com/Spocky69/StarWarsFFG-TraductionFrOggDude/raw/main/compendiums.zip)
2. Unzippez le fichiez compendiums.zip dans le dossier **Data** de **FoundryVTT**
3. Ouvrez ou créez votre world spécifique à la traduction. Activez le module **Babele** et **Star Wars FFG - Traduction Fr OggDude**
4. Allez dans **Paramètres->Configuration des options**, onglet **module**
5. Dans la partie Babele, tapez **compendiums** dans la partie **Translations Files Directory** et cochez la case **Shows Original Name**
6. Relancez FoundryVTT. C'est important pour que le mapping de description soit bien pris en compte
7. Importez les compendiums OggDude
8. Copiez le compendium et renommez le en ajoutant -fr à la fin (exemple oggdude.Gear-fr). Le nom est important car c'est grâce au nom qu'il chargera le bon mapping d'export.
9. Relancez FoundryVTT et ouvrez à nouveau votre monde de traduction.
8. Ouvrez le compendium et commenez la traduction. **!!! Attention !!!** Afin de faciliter l'intégration du compendium ne traduisez pas le titre de l'objet, sinon l'id de l'objet change et le module de traduction devient non fonctionnel.
9. **!!! Attention !!!** Avant de fermer votre World exportez la traduction.
10. Cliquez sur **Translations** dans le haut de la popup de votre compendium. Exportez dans le répertoire '**FoundryVTT\Data\compendiums\fr**'. Choisissez l'option Legacy (par défaut). cliquez sur **Export**.
11. Unzippez le fichier.zip fournit par l'export (exemple world.oggdudegear-fr.zip)
12. Ouvrez le fichier .json obtenu (exemple world.oggdudegear-fr.json)
13. Traduisez le nom des objets directement dans le json **!!! Attention !!!** ne traduisez que la propriété "name" pas le propriété "id" qui doit rester inchangé.

Voir paragraphe **Transmettre les fichiers** pour transmettre le fichier .json



