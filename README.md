# Spinovia GoldenCheetah Gateway

**Connecteur local entre GoldenCheetah pour Windows et Spinovia
Android**\
**Windows 10/11 · x64**

## Français

### À quoi sert ce connecteur ?

[GoldenCheetah](https://www.goldencheetah.org/) est un logiciel de
bureau dédié à l'analyse des activités sportives, notamment cyclistes.
Spinovia permet de retrouver ses activités sur Android, de les consulter
dans son historique et de les exploiter dans ses propres outils
d'analyse.

La passerelle Spinovia GoldenCheetah fait le lien entre ces deux
environnements : elle permet à Spinovia Android de consulter la
bibliothèque GoldenCheetah installée sur un PC Windows et d'importer les
activités que vous choisissez.

Vous pouvez ainsi conserver GoldenCheetah pour votre travail d'analyse
sur ordinateur tout en retrouvant vos sorties dans Spinovia, sur votre
téléphone. L'import est manuel : vous choisissez l'athlète et les
activités à transférer. Il n'y a ni synchronisation automatique ni
transfert par un service cloud.

### Prérequis

-   Un PC sous Windows 10 ou Windows 11, en 64 bits.
-   GoldenCheetah installé, démarré et donnant accès à la bibliothèque
    d'activités souhaitée.
-   Le service REST / API Web local de GoldenCheetah activé dans ses
    préférences. Le port par défaut est `12021` (selon la version de
    GoldenCheetah, le réglage se trouve dans les préférences générales,
    rubrique Intégration / Services API Web).
-   Spinovia Android, dans une version intégrant la synchronisation
    GoldenCheetah.
-   Le PC et le téléphone connectés au même réseau Wi-Fi privé.

Le connecteur autonome ne nécessite pas l'installation de Node.js, npm,
Python, OpenSSL, Git for Windows ou `just`.

### Installation et démarrage

1.  Téléchargez l'archive ZIP de la version souhaitée depuis la section
    **Releases** de ce dépôt.
2.  Extrayez son contenu dans un dossier de votre choix. Ne lancez pas
    l'exécutable directement depuis l'archive ZIP.
3.  Démarrez GoldenCheetah et vérifiez que son service REST local est
    activé.
4.  Double-cliquez sur `Spinovia-GoldenCheetah-Gateway-win-x64.exe`.
5.  Si le pare-feu Windows demande une autorisation, autorisez la
    passerelle uniquement sur les **réseaux privés**. N'autorisez pas
    son accès sur les réseaux publics.

La fenêtre de la passerelle affiche un QR code d'appairage. Laissez
cette fenêtre ouverte pendant toute la synchronisation.

### Appairer Spinovia

1.  Sur le téléphone, ouvrez Spinovia.
2.  Allez dans **Outils → Synchronisation GoldenCheetah**.
3.  Choisissez **Scanner le QR code du PC**, puis scannez le QR code
    affiché dans la fenêtre de la passerelle.
4.  Appuyez sur **Tester la connexion**.
5.  Sélectionnez l'athlète dont vous souhaitez consulter les activités.

Le QR code fournit automatiquement les informations de connexion
nécessaires. Si le scan est impossible, l'écran Spinovia propose une
saisie manuelle des informations affichées par la passerelle.

### Importer des activités

1.  Dans Spinovia, chargez la liste des activités de l'athlète
    sélectionné.
2.  Cochez les activités à importer.
3.  Lancez l'import et attendez le bilan.
4.  Retrouvez ensuite les activités dans l'Historique Spinovia.

Les activités sont importées dans le stockage local du téléphone. Une
fois l'import terminé, elles restent consultables et analysables même
lorsque le PC, GoldenCheetah ou la passerelle sont arrêtés.

Les données transférées dépendent de ce que GoldenCheetah fournit pour
chaque activité : durée, distance, vitesse, puissance, cadence,
fréquence cardiaque, altitude et coordonnées GPS lorsqu'elles existent.
Une activité indoor sans coordonnées GPS reste importable. Le connecteur
ne crée pas de mesures absentes.

**Actualiser une activité déjà importée :** sélectionnez-la à nouveau
dans la liste GoldenCheetah et relancez l'import. Spinovia récupère les
données source récentes et actualise l'activité existante sans créer de
doublon. Les informations ajoutées localement dans Spinovia --- nom
personnalisé, description, notes, photos, étiquettes et intervalles de
pause --- sont conservées.

### Arrêter la passerelle

Dans la fenêtre de la passerelle, appuyez sur `Ctrl+C`. Le serveur local
s'arrête et le jeton de la session est invalidé.

### Sécurité et confidentialité

-   La communication entre le téléphone et le PC utilise HTTPS sur le
    réseau local.
-   Le service REST de GoldenCheetah reste accessible uniquement sur le
    PC, à l'adresse locale `127.0.0.1:12021`. Il ne doit pas être exposé
    au réseau.
-   La passerelle est accessible sur le réseau privé via le port TCP
    `12022` par défaut.
-   Le QR code contient un jeton temporaire. Un nouveau jeton est généré
    à chaque démarrage ; un ancien QR code ne permet donc pas de se
    reconnecter.
-   Le certificat HTTPS et sa clé privée sont conservés dans le profil
    Windows de l'utilisateur, sous
    `%LOCALAPPDATA%\Spinovia\GoldenCheetahGateway`. L'accès à la clé
    privée est restreint au compte Windows courant.
-   Le QR code est produit localement. La passerelle ne transmet pas les
    activités à un service Internet et n'ajoute pas de télémétrie.
-   Ne partagez jamais le QR code ou une capture d'écran de celui-ci :
    ils contiennent les informations d'accès à la session.
-   Ne créez aucune redirection de port sur votre routeur et n'ouvrez
    pas le port REST `12021`.

### Dépannage

-   **La passerelle indique que GoldenCheetah ne répond pas :** démarrez
    GoldenCheetah et vérifiez l'activation de son service REST local.
-   **Spinovia ne trouve pas le PC :** vérifiez que le téléphone et le
    PC utilisent le même Wi-Fi privé, que le réseau n'isole pas les
    appareils et que le pare-feu autorise le port TCP `12022` sur le
    profil privé.
-   **Le jeton ou le certificat est refusé :** arrêtez puis redémarrez
    la passerelle et scannez le nouveau QR code.
-   **Aucun athlète n'est proposé :** vérifiez que la bibliothèque est
    accessible dans GoldenCheetah et que son API REST locale retourne
    bien les athlètes.

Ne désactivez pas la vérification du certificat TLS pour contourner un
problème de connexion.

### Projet indépendant

Ce connecteur est un logiciel tiers indépendant. Il n'est ni affilié au
projet GoldenCheetah, ni approuvé ou pris en charge par ses
développeurs.

**Spinovia GoldenCheetah Gateway is an independent third-party
connector. It is not affiliated with, endorsed by, or supported by the
GoldenCheetah project or its maintainers.**

GoldenCheetah est cité uniquement pour identifier le logiciel avec
lequel ce connecteur interagit. Les noms et marques correspondants
restent la propriété de leurs détenteurs respectifs.

Les licences et notices des bibliothèques intégrées sont fournies dans
`THIRD-PARTY-NOTICES.txt`.

------------------------------------------------------------------------

## English

### What is this connector for?

[GoldenCheetah](https://www.goldencheetah.org/) is desktop software for
analysing sports activities, especially cycling. Spinovia lets you keep
your activities on Android, browse them in your activity history and use
Spinovia's own analysis tools.

The Spinovia GoldenCheetah Gateway connects these two environments. It
allows Spinovia on Android to access the GoldenCheetah library on a
Windows PC and import the activities you select.

You can therefore keep using GoldenCheetah for desktop analysis while
making your rides available in Spinovia on your phone. Imports are
manual: you choose the athlete and the activities to transfer. There is
no automatic synchronisation and no cloud relay.

### Requirements

-   A 64-bit PC running Windows 10 or Windows 11.
-   GoldenCheetah installed and running, with access to the activity
    library you want to use.
-   GoldenCheetah's local REST / Web API enabled in its preferences. The
    default port is `12021` (depending on the GoldenCheetah version,
    this setting is under general preferences, Integration / Web API
    Services).
-   Spinovia for Android, with GoldenCheetah synchronisation support.
-   The PC and Android phone connected to the same private Wi-Fi
    network.

The standalone gateway does not require Node.js, npm, Python, OpenSSL,
Git for Windows or `just` to be installed.

### Install and start

1.  Download the ZIP archive for the desired version from this
    repository's **Releases** section.
2.  Extract its contents to a folder. Do not run the executable from
    inside the ZIP archive.
3.  Start GoldenCheetah and make sure its local REST service is enabled.
4.  Double-click `Spinovia-GoldenCheetah-Gateway-win-x64.exe`.
5.  If Windows Firewall asks for permission, allow the gateway on
    **private networks only**. Do not allow it on public networks.

The gateway window displays a pairing QR code. Keep this window open for
the entire synchronisation.

### Pair Spinovia

1.  Open Spinovia on your Android phone.
2.  Go to **Tools → GoldenCheetah Synchronisation**.
3.  Choose **Scan PC QR code** and scan the code displayed in the
    gateway window.
4.  Tap **Test connection**.
5.  Select the athlete whose activities you want to browse.

The QR code automatically provides the connection details. If scanning
is not possible, Spinovia offers manual entry using the information
displayed by the gateway.

### Import activities

1.  In Spinovia, load the activity list for the selected athlete.
2.  Select the activities you want to import.
3.  Start the import and wait for the summary.
4.  The imported activities will then be available in Spinovia's
    History.

Activities are stored locally on the phone. Once imported, they remain
available for browsing and analysis even when the PC, GoldenCheetah or
the gateway is no longer running.

The transferred data depends on what GoldenCheetah provides for each
activity: duration, distance, speed, power, cadence, heart rate,
altitude and GPS coordinates when available. Indoor activities without
GPS coordinates can still be imported. The connector does not fabricate
missing measurements.

**Refresh an activity that was already imported:** select it again in
the GoldenCheetah list and run the import again. Spinovia fetches the
latest source data and updates the existing activity without creating a
duplicate. Information added locally in Spinovia --- custom name,
description, notes, photos, tags and pause intervals --- is preserved.

### Stop the gateway

In the gateway window, press `Ctrl+C`. The local server stops and the
session token is invalidated.

### Security and privacy

-   Communication between the phone and PC uses HTTPS over the local
    network.
-   GoldenCheetah's REST service remains accessible only on the PC at
    `127.0.0.1:12021`. It must not be exposed to the network.
-   The gateway is available on the private network through TCP port
    `12022` by default.
-   The QR code contains a temporary token. A new token is generated at
    every start, so an old QR code cannot be used to reconnect.
-   The HTTPS certificate and private key are stored in the Windows
    user's profile under `%LOCALAPPDATA%\Spinovia\GoldenCheetahGateway`.
    Access to the private key is restricted to the current Windows
    account.
-   The QR code is generated locally. The gateway does not send
    activities to an Internet service and does not add telemetry.
-   Never share the QR code or a screenshot of it: it contains the
    session access details.
-   Do not create router port forwarding and do not expose REST port
    `12021`.

### Troubleshooting

-   **The gateway reports that GoldenCheetah is not responding:** start
    GoldenCheetah and check that its local REST service is enabled.
-   **Spinovia cannot reach the PC:** make sure both devices use the
    same private Wi-Fi network, that the network does not isolate
    clients, and that Windows Firewall allows TCP port `12022` on the
    private profile.
-   **The token or certificate is rejected:** stop and restart the
    gateway, then scan the new QR code.
-   **No athlete is listed:** check that the library is available in
    GoldenCheetah and that its local REST API returns the athlete list.

Do not disable TLS certificate verification to work around a connection
problem.

### Independent third-party software

This connector is independent third-party software. It is not affiliated
with, endorsed by, or supported by the GoldenCheetah project or its
maintainers.

GoldenCheetah is mentioned solely to identify the software this
connector communicates with. All related names and trademarks remain the
property of their respective owners.

Licences and notices for bundled libraries are provided in
`THIRD-PARTY-NOTICES.txt`.
