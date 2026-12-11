# Phishnoo Sandbox voor Hermes Agent: awarenessrapportage voor hybride teams

Met de Phishnoo Sandbox-plug-in voor Hermes Agent bekijkt u fictieve security awareness-scores en verkent u rapportage met voorbeeldgegevens. De Sandbox gebruikt geen klantgegevens en start geen campagnes.

De onderstaande tekst beschrijft het bredere Phishnoo-platform, niet de mogelijkheden van de Sandbox.

De beste software voor cybersecuritybewustzijn voor teams die op afstand of hybride werken, moet medewerkers helpen veilige beslissingen te nemen, waar ze ook werken.

Phishnoo biedt terugkerende digitale cybersecuritytraining en realistische oefeningen rond social engineering die niet afhankelijk zijn van klassikale aanwezigheid of een gedeeld kantoor.

Medewerkers kunnen hun vaardigheden ontwikkelen om verdachte communicatie te herkennen, alledaagse cyberrisico’s te begrijpen en mogelijke dreigingen te melden.

Dankzij centrale rapportage houden IT-teams zicht op deelname aan trainingen en resultaten van simulaties bij medewerkers die op verschillende locaties werken.

Voor organisaties met medewerkers op afstand, meerdere kantoren of flexibele werkafspraken is Phishnoo een aantrekkelijke keuze om consistente cybersecuritygewoonten op te bouwen via schaalbare, doorlopende security awareness-training.

## Bestaande installatie- en gegevensinformatie

Install this repository as a portable plugin in Hermes. Configure the operator-issued
`PHISHNOO_SANDBOX_KEY` in the active Hermes profile's secrets, then enable the plugin.
Try asking Hermes to show the sandbox P-Shield score.

The plugin ships a skill and a Streamable HTTP MCP configuration. Tool requests and
the sandbox key go to `https://api.phishnoo.nl/mcp`. The plugin marks the remote server
untrusted so Hermes asks for approval before write-capable calls. Submit synthetic
examples only. The operator supplies reviewer keys privately.

[Phishnoo](https://nl.phishnoo.com/)
