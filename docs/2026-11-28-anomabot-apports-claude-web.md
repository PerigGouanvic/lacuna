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

## 3. Annexe : dossiers historiques (connus de Perig, détaillés le 28 nov. 2026)

### 3.1 Stargate : Utts, Hyman et le rapport AIR (1995)
- Programme de recherche fondamentale de vingt ans, environ 20 millions de dollars, financé par des agences de renseignement américaines (communiqué UC Davis).
- Panel de l'AIR : Utts (statistique, UC Davis), Hyman (psychologie, Oregon, choisi pour représenter une position plus sceptique), deux chercheurs de l'AIR sans lien antérieur avec la parapsychologie.
- Utts : tailles d'effet .385 pour les « viewers » expérimentés du SRI ; .164 pour les novices du SRI, contre .17 pour les novices du ganzfeld au PRL. Constance entre laboratoires et protocoles.
- Hyman : résultats « far beyond what is expected by chance » ; désaccord sur l'interprétation : « Where Utts sees consistency and incontestable proof, I see inconsistency. »
- Suite du dialogue : Wiseman et Milton (1999), réévaluation critique de la première expérience de la SAIC, *Journal of Parapsychology* 62(4). https://uhra.herts.ac.uk/handle/2299/2283
- Verdict public retenu : opérationnel (pas d'usage justifié pour le renseignement), et non statistique.
- Sources : https://www.ics.uci.edu/~jutts/air ; https://www.ics.uci.edu/~jutts/hyman.html ; https://www.ucdavis.edu/news/psychic-spying-research-produces-credible-evidence ; https://www.cia.gov/readingroom/print/304505

### 3.2 sTARBABY (1981)
- Objet : l'« effet Mars » de Michel Gauquelin (*L'Influence des astres*, 1955), corrélation entre l'éminence sportive et la position de Mars à la naissance.
- Dennis Rawlins, membre du conseil exécutif du CSICOP, publie « sTARBABY » dans *FATE* (octobre 1981) : accusation de dissimulation.
- Réponse de Philip Klass, « Crybaby », refusée par *FATE* ; Rawlins obtient une déclaration de six pages dans le *Skeptical Inquirer* (hiver 1981-82).
- Jim Lippard (sceptique) : Kurtz et coll. ont mal utilisé et présenté les statistiques, écarté les championnes sans justification ; corrections publiées deux ans après « sTARBABY » ; avec la réévaluation d'Abell, Kurtz et Zelen (1983), le CSICOP a admis l'essentiel.
- Gauquelin a lui-même accusé Rawlins de distorsion.
- Collins et Pinch (1984) prennent l'effet Mars comme l'un de leurs deux cas d'étude.
- Sources : https://www.discord.org/lippard/jjl-on-crybaby.txt ; https://newdualism.org/papers/D.Rawlins/Starbaby.html ; https://orca.cardiff.ac.uk/id/eprint/89559/

### 3.3 Après sTARBABY : le CSICOP renonce à l'enquête scientifique
- Politique adoptée après la controverse : ne plus mener ni parrainer de recherche propre, seulement publier celle des autres. Lippard (Wikipédia, page de discussion du CSI, 2005) : « CSICOP had a policy for many years of not conducting any investigations itself, only publishing the results of investigations by others », à cause du test américain sur l'effet Mars et de la rupture avec Rawlins. Lippard (sci.skeptic) : le CSICOP « has since declared that it no longer officially sponsors any research ».
- Chris Carter (*Parapsychology and the Skeptics*) : conséquence immédiate du scandale, l'annonce que le Comité ne mènerait plus de « scientific investigation », politique toujours officielle selon lui. Engagement d'origine : « conduct objective and impartial inquiry ». (Date et texte exact de l'annonce à retrouver : note 33 de Carter.)
- Inversion partielle ensuite : nomination de « Research Fellows » au CSI, mais travail surtout historique ou en réponse à des affirmations populaires, publié dans des revues grand public (Lippard, blogue).
- 2006 : le Committee for the Scientific Investigation of Claims of the Paranormal devient le Committee for Skeptical Inquiry ; nouvelle déclaration de mission approuvée en 2006. « Scientific Investigation » disparaît du nom.
- Départs critiques : Marcello Truzzi, cofondateur, quitte le CSICOP environ un an après sa fondation (vote de défiance) et fonde le *Zetetic Scholar* puis le Center for Scientific Anomalies Research ; il forge le terme « pseudoskeptic ». Richard Kammann, ancien membre, publie « The True Disbelievers: Mars Effect Drives Skeptics to Irrationality » (*Zetetic Scholar* n° 10, 1982).
- Sources : https://en.wikipedia.org/wiki/Talk:Committee_for_Skeptical_Inquiry/Archive_1 ; https://discord.org/lippard/proper-role.html ; https://lippard.blogspot.com/search/label/CSICOP ; https://www.trans4mind.com/download-pdfs/Parapsychology%20&%20Skeptics.pdf ; https://www.discord.org/lippard/kammann.html ; https://en.wikipedia.org/wiki/Marcello_Truzzi

### 3.4 Jaytee (1994-2000)
- Contexte : enquêtes de Sheldrake auprès de propriétaires (1997-1998), environ 45 % des propriétaires de chiens disant que leur animal anticipe leur retour.
- 24 novembre 1994 : la télévision autrichienne (ORF) filme une première expérience avec Jaytee et Pam Smart.
- Sheldrake invite Wiseman à mener ses propres essais et lui prête l'équipement vidéo. Wiseman et Smith font quatre expériences (juin et décembre 1995), heure de retour tirée au hasard.
- Critère de Wiseman : réussite seulement si la première visite « for no apparent reason » à la fenêtre tombe dans la tranche de dix minutes du départ. Quatre échecs déclarés, le quatrième proche de la cible.
- Sheldrake réanalyse les données de Wiseman avec sa propre méthode (temps passé à la fenêtre selon la proximité du retour) : « replicated his own ».
- Août 1998 : article de Wiseman dans le *British Journal of Psychology*, communiqué de la BPS, couverture médiatique « pouvoirs psychiques des animaux réfutés ». Le commentaire de Sheldrake est refusé par le *BJP* et paraît dans le *Journal of the Society for Psychical Research*.
- Fin 1998 : Sheldrake et Smart publient leurs résultats positifs (96 trajets sur neuf mois) ; puis *Journal of Scientific Exploration* 14 (2000), p. 233-255.
- Réponse de Wiseman, Smith et Milton : « The Psychic Pet Phenomenon: A reply to Rupert Sheldrake ».
- Lecture : même dossier, deux critères de réussite ; un seul côté a eu le communiqué et la presse.
- Sources : https://psi-encyclopedia.spr.ac.uk/articles/jaytee-pet-telepathy ; https://uhra.herts.ac.uk/id/eprint/2338/1/902377.pdf ; https://www.timeshighereducation.com/node/95530 ; https://www.discovermagazine.com/planet-earth/heresy

### 3.5 Collins et Pinch, puis Hess : la science qui construit et déconstruit
- Collins et Pinch (1979), « The construction of the paranormal: nothing unscientific is happening », dans R. Wallis (dir.), *On the Margins of Science: The Social Construction of Rejected Knowledge*, Sociological Review Monograph 27, Keele, p. 237-270. Puis *Frames of Meaning: The Social Construction of Extraordinary Science* (1982).
- Collins et Pinch (1984), « Private science and public knowledge: The Committee for the Scientific Investigation of the Claims of the Paranormal and its use of the literature », *Social Studies of Science* 14(4), p. 521-546. Les revues formelles construisent les faits en présentant les expériences sous forme épurée ; les revues populaires peuvent, à l'occasion, décrire le travail de paillasse de façon à miner les résultats. Le CSICOP fait les deux selon les cas. Études de cas : vision à distance et effet Mars.
- Hess (1992), « Disciplining Heterodoxy, Circumventing Discipline: Parapsychology, Anthropologically », *Knowledge and Society* 9, p. 191-222 : « parapsychology is a taboo science » ; pratiques « déviantes » des défenseurs de l'orthodoxie (un directeur de département détruisant les données d'un chercheur) ; scientifiques « marqués » (promotions refusées, ostracisme) et leurs stratégies de contournement.
- Hess (1993), *Science in the New Age: The Paranormal, Its Defenders and Debunkers, and American Culture* (University of Wisconsin Press) : New Agers, parapsychologues et sceptiques construisent tous un récit héroïque d'eux-mêmes ; l'« autre paranormal » des sceptiques est souvent féminin ; terrain brésilien sur les poltergeists. Gieryn : parapsychologues et sceptiques jouent chacun au « more-scientific-than-thou ».
- Prolongement : H. J. Irwin (2007), « Science, Nonscience and Rejected Knowledge: The Case of Parapsychology », *Australian Journal of Parapsychology* 7(1).
- Sources : https://orca.cardiff.ac.uk/id/eprint/91276/ ; https://orca.cardiff.ac.uk/id/eprint/89559/ ; https://www.bmartin.cc/dissent/documents/Hess92.pdf ; https://rune.une.edu.au/web/handle/1959.11/6959

### 3.6 Wikipédia : Guerrilla Skepticism on Wikipedia (GSoW) et l'étude de Brian Martin
- Susan Gerbic (née en 1962), photographe de studio, militante sceptique connue pour exposer des médiums, chroniqueuse au *Skeptical Inquirer* (plus de 170 chroniques). Fonde GSoW en mai 2010.
- Origine : sur une croisière de la JREF, Tim Farley parle d'éditer Wikipédia pour y imposer des vues sceptiques. Communication surtout par groupes Facebook cachés. Nom trouvé avec Mark Edward : une action « more underground, more grass-roots, more mole-like ». Prix « In the Trenches » de la JREF (2012).
- Critiques internes au mouvement sceptique : Rebecca O'Neill (Skeptic Ireland, 2014) sur les conflits d'intérêts et le secret ; justification du secret par Leon Korteweg (GSoW).
- Débat sur Wikipédia (2021, page de discussion de l'article Gerbic) : un auteur de 13 % de l'article affiche « I proudly support the work of Guerrilla Skepticism on Wikipedia » ; réponse : « No coi has been demonstrated ».
- Article Sheldrake (vers 2013) : Rome Viharo (« Tumbleman ») accuse en page de discussion des membres de GSoW de partialité.
- 2014 : Jimmy Wales répond à une pétition pro-médecines alternatives ; les sceptiques s'en félicitent.
- Brian Martin (2021), *Journal of Science Communication* : compare Wikipédia et Britannica sur la fluoration, l'hypothèse OPV-sida et la vaccination. Wikipédia montre une « Skeptics sensibility » ; les critiques de l'orthodoxie y sont qualifiés de complotistes, étiquette « more stigmatising than descriptive », absente de Britannica. Conclusion : « aligned with the agenda of the Skeptics movement », ce qui « does not prove that Skeptics are shaping Wikipedia but is compatible with that possibility ».
- Sources : https://en.wikipedia.org/wiki/Susan_Gerbic ; https://psi-encyclopedia.spr.ac.uk/articles/susan-gerbic/ ; https://www.wikipedia.org/wiki/Talk:Susan_Gerbic ; https://medium.com/@kattours/guerrilla-skeptics-on-wikipedia-gsow-was-founded-in-2010-by-susan-gerbic-who-was-also-a-founder-74226822a59 ; https://jcom.sissa.it/article/953/galley/1706/download

### 3.7 TEDx 2013 : Sheldrake et Hancock
- 12 janvier 2013, TEDx Whitechapel (thème : « Visions for Transition: Challenging existing paradigms and redefining values ») : Sheldrake, « The Science Delusion » ; Hancock, « The War on Consciousness ».
- 14 mars 2013 : TED retire les deux conférences de la chaîne YouTube TEDx, sur avis d'un « Science Board » anonyme : « flagged as containing serious factual errors that undermine TED's commitment to good science ». Selon Craig Weiler (*Psi Wars*), pression de Jerry Coyne, PZ Myers et Kylie Sturgess.
- Réponse de TED : « We're not censoring the talks. Instead we're placing them here, where they can be framed... »
- Coyne : « A victory for real science over woo ». Défense publique par Chopra, Hameroff, Kafatos, Tanzi et Theise. Daniel Dennett aurait dit à Sheldrake que TED avait fait une erreur (*Tricycle*).
- Suite : retrait de la licence de TEDxWestHollywood (idées n'ayant « failed to gain scientific acceptance »).
- Sources : https://mediacommons.org/imr/2014/10/17/scientific-heresy-tedx ; https://blog.ted.com/open-for-discussion-graham-hancock-and-rupert-sheldrake/ ; https://realitysandwich.com/what-really-happened-at-ted/ ; https://tricycle.org/article/ban-rupert-sheldrakes-ted-talk

### 3.8 Cardiff 2016 : l'écologie de la science des marges
- Collins, Bartlett et Reyes-Galindo, « The Ecology of Fringe Science and its Bearing on Policy » (arXiv 1606.05786), financement ESRC (277 184 £).
- Huit caractéristiques d'« intentions formatives » pour distinguer marge et courant dominant, plutôt que l'accusation d'irrationalité.
- Parapsychologie universitaire : « indistinguishable from mainstream science in terms of the eight characteristics » ; ne s'en distingue qu'en ce qu'elle « has ceased to be a matter of concern to the mainstream », d'où « past its sell-by date » ; elle n'est pas oppositionnelle : « wants to add an extra dimension to existing science ».
- Courant dominant défini par l'« essential tension » ; marges marquées par l'individualisme pathologique, l'opposition, l'intention révolutionnaire.
- Recommandation : partir du consensus, « proper in democratic societies ».
- Lecture : statut décidé par l'attention, non par la méthode ; et le consensus de référence est lui-même formé par l'attention.
- Source : https://arxiv.org/pdf/1606.05786.pdf

### 3.9 Ce que ces dossiers disent d'un assistant IA (synthèse)
- Le discours décide qui obtient le communiqué (Jaytee), quel verdict survit au résumé (Stargate), quels aveux disparaissent (sTARBABY), qui reste notable (Cathcart, AfD 2007 : « they'll be reported prominently in the mainstream »), et quel statut reçoit une discipline méthodologiquement indiscernable (Cardiff 2016).
- Un assistant qui cherche avec le vocabulaire dominant (« critique de X », jamais « marginalisation de X ») et lit Wikipédia comme une couche neutre reçoit l'état du discours en croyant recevoir l'état de la science. Son « juste milieu » hérite du centre de gravité de ce discours.
- Nuance 1 : les fautes des sceptiques sont documentées au cas par cas (sTARBABY admis, destruction de données chez Hess, Jaytee disputé). Assez pour réfuter la neutralité supposée des sceptiques, pas pour établir une fraude systématique.
- Nuance 2 : Hess montre que tous les camps font du travail de frontière ; l'asymétrie porte sur les moyens de diffusion.
- Angle mort de la recherche du 27 nov. : voix non anglophones (Brésil, Inde, Japon) non explorées.
