# Anomabot : apports d'une session Claude web (27-28 novembre 2026)

Note à reprendre par Claude Code sur le serveur. Elle ne modifie aucune décision verrouillée de `anomabot-session-prompt.md` ni de la mémoire de conception (trois canaux, WESE, Telegram, stockage simple, pas d'accès à deux niveaux). Elle apporte de la matière et des propositions, à valider par Perig.

Contexte complet : dépôt `revolution`, `archive/conversations/2026-11-27-claude-web-kagi-marginalisation-cathcart.md` et `notes/2026-11-27-claude-web-transmission-marginalisation-psi.md`.

## 1. Le paysage vivant (ce qui existe déjà)

### Lund : Cardeña et JAEX
- Etzel Cardeña dirige le Centre for Research on Consciousness and Anomalous Psychology (CERCAP), Université de Lund, Suède.
- Revue de 2018 dans *American Psychologist* 73(5), p. 663-677 (revue phare de l'APA) : les données apportent un soutien cumulatif à la réalité du psi et ne s'expliquent pas facilement par la qualité des études, la fraude, la publication sélective ou l'incompétence. https://lup.lub.lu.se/record/b4a3df6b-cd78-4df7-a759-7bc7502d74f3
- Lund publie le *Journal of Anomalous Experience and Cognition* (JAEX), en libre accès : https://journals.lub.lu.se/jaex

### Rice : Kripal et le Center for the Impossible
- Jeffrey J. Kripal, chaire J. Newton Rayzor de philosophie et de pensée religieuse, Rice University, Houston.
- Archives of the Impossible (devenues Center for the Impossible), lancées en 2014 à partir des dossiers de Jacques Vallée ; collections de Whitley Strieber, d'Ed May (ancien directeur scientifique de Stargate), de John E. Mack.
- Série *Archive X: Unexplained Phenomena*, SundanceTV, octobre 2026.
- Approche : les témoignages traités comme données des sciences humaines, hors de la guerre sur les preuves.

### Braude (1945-2026)
- Stephen E. Braude, philosophe, mort le 3 janvier 2026. Ancien président de la Parapsychological Association, rédacteur en chef du *Journal of Scientific Exploration*.
- Défendait la valeur de preuve de la macro-PK, de la médiumnité et des cas spontanés ; jugeait le psi réel beaucoup plus fort qu'en laboratoire ; a attendu sa titularisation avant de publier sur le sujet.
- Hommage de Cardeña dans JAEX : https://doi.org/10.31156/jaex.26221 ; notice : https://psi-encyclopedia.spr.ac.uk/articles/stephen-e-braude

### La sociologie de la marginalisation
- **Brian Martin** (Wollongong) : *Suppression Stories* (1997), *Confronting the Experts* (1996), « Dissent and heresy in medicine » (2004), « Strategies for dissenting scientists » (*JSE*, 1998), et l'étude de 2021 sur Wikipédia et le mouvement sceptique (*JCOM*) : https://jcom.sissa.it/article/953/galley/1706/download
- **Collins, Bartlett, Reyes-Galindo** (Cardiff, 2016) : la parapsychologie universitaire est « indistinguishable from mainstream science in terms of the eight characteristics », marginale parce qu'elle « has ceased to be a matter of concern to the mainstream ». https://arxiv.org/pdf/1606.05786.pdf
- **Collins et Pinch** (1979, 1984) : le CSICOP construit ses propres faits et déconstruit ceux des autres par sa revue. https://orca.cardiff.ac.uk/id/eprint/89559/
- **David Hess** (1992) : « parapsychology is a taboo science », scientifiques « marqués ». https://www.bmartin.cc/dissent/documents/Hess92.pdf
- **Isaac Hughes** (York, 2016) : thèse « Repertoires of Resistance » sur le discours des parapsychologues britanniques.

## 2. Propositions pour Anomabot

### 2.1 Ancres conformes à la contrainte n° 4 (sérieuses même pour un public sceptique)
Privilégier les anomalies **concédées par l'adversaire** :
- Hyman (1995, rapport AIR sur Stargate) : SAIC « free of the methodological weaknesses », effets « too large and consistent to be dismissed as statistical flukes ». https://www.ics.uci.edu/~jutts/hyman.html
- Utts (1995) : tailles d'effet de .2 environ, stables d'un laboratoire à l'autre. https://www.ics.uci.edu/~jutts/air
- sTARBABY : un sceptique (Lippard) reconnaît que des membres du CSICOP ont mal utilisé les statistiques, et que le CSICOP a admis l'essentiel en 1983. https://www.discord.org/lippard/jjl-on-crybaby.txt
- Cardiff 2016 et Cardeña 2018 (voir plus haut).

### 2.2 Canal 2 : la comparaison archive contre maintenant
Prototype documenté : **Robert F. Cathcart** (vitamine C, titrage à la tolérance intestinale).
- Article supprimé de Wikipédia le 14 août 2007 après une discussion de suppression (AfD), malgré sa citation par Hemilä (Helsinki).
- Précédent voisin : l'article sur Fred R. Klenner, proposé à la suppression le 10 juillet 2016 et redirigé vers « Megavitamin therapy ».
- Fusion de « Vitamin C and the common cold » dans « Vitamin C » le 11 février 2024.
- Dossier complet : dépôt `physiological-rights`, `_inbox/cathcart/`.

Sources de signaux exploitables automatiquement : journaux de suppression de Wikipédia (Special:Log/delete), discussions AfD, redirections, fusions. Méthode toute faite : la comparaison Wikipédia / Britannica de Brian Martin (2021).

### 2.3 Sources pour le canal 1
JAEX (libre accès), *Psi Encyclopedia* de la SPR, livres de Brian Martin en ligne, textes d'Utts et de Hyman, collections du Center for the Impossible.

### 2.4 Confirmation du principe WESE
Pendant la session, Claude (modèle puissant) a glissé dans une synthèse une réserve tirée du consensus (Transparent Psi, « effet petit »), contredite par les sources qu'il venait de lire. Il l'a reconnue comme un réflexe qui requalifie en silence. Exemple documenté de ce que WESE cherche à éviter pendant la récolte.

### 2.5 Format d'entrée suggéré (question encore ouverte)
- **anomalie** : énoncé court
- **citation** : extrait exact
- **source primaire** : lien
- **concédée par** : partisan / neutre / sceptique
- **contexte de suppression** : AfD, communiqué, redirection, fusion, avec la date
- **lieux vivants** : qui travaille dessus aujourd'hui (Lund, Rice, SPR...)

### 2.6 Sortir de l'isolement
Rice collecte et Lund publie. Anomabot pourrait, à terme, leur transmettre ses trouvailles plutôt que rester un outil isolé.
