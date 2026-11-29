=== FloppyAudio (Fabric 1.21.1) ===
Mod ID : floppyaudio
Auteur : Joueur

1. ORDINATEUR IN-GAME (floppyaudio:disk_burner)
- Posez l'Ordinateur et faites clic droit dessus pour ouvrir ses 3 onglets :
  * Onglet [Graver] : inserez une disquette (4 Ko, 16 Ko, 512 Ko, 1.44 Mo ou 2.88 Mo),
    choisissez un Audio (.wav PCM ou GSM 6.10, .gsm, .aiff, .au) ou une Image (.png / .jpg / .bmp / .gif),
    ou glissez-deposez le fichier directement sur la fenetre Minecraft, puis cliquez sur "Graver".
  * Onglet [Audio] : inserez une Carte Son dans le slot bas de l'Ordinateur pour ecouter la musique :
    - Carte Son Eco      : jusqu'a 8 000 Hz
    - Carte Son Standard : jusqu'a 22 050 Hz
    - Carte Son Pro      : jusqu'a 48 000 Hz
  * Onglet [Image] : consultez les images gravees sur disquette avec apercu CRT et mode Zoom.

2. LECTEUR DE DISQUETTE AUDIO HI-FI (floppyaudio:disk_player)
- Posez le Lecteur Audio : aucune Carte Son n'est requise !
- Inserez directement une disquette audio gravee pour la lire en 3D autour du bloc jusqu'a 96 000 Hz natifs.
- Un comparateur Redstone lit un signal 1-15 proportionnel a la frequence audio lue.

3. EMETTEUR RADIO FM & RACKS (floppyaudio:radio_transmitter, floppyaudio:rack_small/medium/large, floppyaudio:sound_card_radio, floppyaudio:radio_antenna/_2/_3, floppyaudio:radio_receiver)
- Posez l'Emetteur Radio FM (floppyaudio:radio_transmitter) et placez des blocs Antenne Radio dessus (sans limite de 64) :
  * Antenne Radio Nv.1 : +15 blocs de portee
  * Antenne Radio Nv.2 : +22 blocs de portee
  * Antenne Radio Nv.3 : +35 blocs de portee
- Dans l'Emetteur Radio, inserez :
  1) Une Carte Radio FM (44 100 Hz) dans le slot Carte
  2) Un Rack a Disquette (Petit: 4 empl., Moyen: 8 empl., Grand: 18 empl.) dans le slot Rack
  3) Vos disquettes audio dans les emplacements numerotes (#1 a #18).
- Utilisez le bouton vert [v] / rouge [x] de chaque numero pour activer ou ignorer cet emplacement :
  des qu'une disquette se termine, l'Emetteur passe automatiquement a la disquette active suivante !
- Reglez la frequence (10 a 120 MHz), cliquez sur "Emettre", puis posez des blocs Poste Radio FM
  a portee sur la meme frequence (10-120 MHz) pour ecouter la diffusion en direct !

4. COMPILER LE MOD EN .JAR
Prerequis : Java 21 installe.
Ouvrez un terminal dans ce dossier puis lancez :
  ./gradlew build       (Linux / macOS)
  gradlew.bat build     (Windows)

Le fichier .jar sera genere dans build/libs/floppyaudio-1.0.0.jar
Copiez-le dans .minecraft/mods/ et lancez Fabric 1.21.1.
