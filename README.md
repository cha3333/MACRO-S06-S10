
Bonjour,

Cette riposte est selon moi primordiale et urgente avant décret.

Apres échange avec Notre président GPPEP Joël MERCY, je propose que chacun adresse un Email à ses Députés (ées) et Sénateur (trice) départementaux.
Afin de vous faciliter ta tache, j'ai créé une macro qui va chercher nos élus en leur envoi de façon personnalisée le texte suivant :
- Il vous faudra ouvrir Gmail dans un explorateur (chrome par exemple)
- puis double cliquer sur la macro :   contact-élus ok.html
<img width="474" height="205" alt="image" src="https://github.com/user-attachments/assets/465f6f78-f9d6-45c5-8a3c-0c404ffc52fb" />

ICI
(https://github.com/user-attachments/files/35812996/contact-elus.ok.html)

[Uploa<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Contacter mes élus</title>
<style>
  body { font-family: system-ui, sans-serif; margin: 2rem; }
  .btn { background:#1a4fa0; color:#fff; border:0; padding:.8rem 1.4rem; border-radius:8px; font-size:1rem; cursor:pointer; }
  .btn:hover { background:#143d7c; }
  .overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,.55); align-items:center; justify-content:center; z-index:1000; }
  .overlay.open { display:flex; }
  .modal { background:#fff; color:#111; padding:1.5rem; border-radius:12px; width:min(460px,92vw); max-height:90vh; overflow:auto; }
  .modal h2 { margin-top:0; }
  .modal label { display:block; margin:.8rem 0 .25rem; font-weight:600; }
  .modal input, .modal select { width:100%; padding:.6rem; font-size:1rem; box-sizing:border-box; }
  .row { display:flex; gap:.6rem; justify-content:flex-end; margin-top:1.2rem; }
  .btn.sec { background:#e5e7eb; color:#111; }
  #resultats { display:none; }
  #resultats a { display:block; margin:.5rem 0; text-decoration:none; text-align:center; }
  .info { font-size:.9rem; color:#555; }
</style>
</head>
<body>

<h1>Ma page</h1>
<button class="btn" id="ouvrir">Écrire à mes élus</button>

<div class="overlay" id="overlay">
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="titre">
    <h2 id="titre">Écrire à mes élus</h2>

    <!-- Étape 1 : formulaire -->
    <div id="formulaire">
      <label for="prenom">Prénom</label>
      <input id="prenom" type="text" autocomplete="given-name">
      <label for="nom">Nom</label>
      <input id="nom" type="text" autocomplete="family-name">
      <label for="email">Votre adresse Gmail (celle d’envoi)</label>
      <input id="email" type="email" autocomplete="email" placeholder="prenom.nom@gmail.com">
      <label for="dept">Département</label>
      <select id="dept"><option value="">— Choisir —</option></select>
      <p class="info" id="erreur" style="color:#b00020"></p>
      <div class="row">
        <button class="btn sec" id="fermer1">Annuler</button>
        <button class="btn" id="valider">Continuer</button>
      </div>
    </div>

    <!-- Étape 2 : liens d'envoi -->
    <div id="resultats">
      <p>Cliquez sur chaque bouton : Gmail s’ouvre dans un nouvel onglet avec l’email déjà rédigé. Il ne reste qu’à cliquer sur « Envoyer ». Vous devez être connecté(e) à votre compte Gmail.</p>
      <div id="liens"></div>
      <div class="row"><button class="btn sec" id="fermer2">Fermer</button></div>
    </div>
  </div>
</div>

<script>
/* =========================================================
   >>> ÉTAPE 1 : COLLEZ ICI VOS LISTES DE DESTINATAIRES
   Pour chaque département : 4 listes d'adresses email.
   ========================================================= */
const DATA = {
  "Ain": {
    "deputes": [
      "jerome.buisson@assemblee-nationale.fr",
      "marc.chavent@assemblee-nationale.fr",
      "romain.daubie@assemblee-nationale.fr",
      "xavier.breton@assemblee-nationale.fr"
    ],
    "deputees": [
      "olga.givernet@assemblee-nationale.fr"
    ],
    "senateurs": [],
    "senatrices": [
      "pauline.martin@senat.fr",
      "s.goy-chavent@senat.fr",
      "v.baude@senat.fr"
    ]
  },
  "Aisne": {
    "deputes": [
      "eddy.casterman@assemblee-nationale.fr",
      "jocelyn.dessigny@assemblee-nationale.fr",
      "jose.beaurain@assemblee-nationale.fr",
      "julien.dive@assemblee-nationale.fr",
      "nicolas.dragon@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "a.lefevre@senat.fr",
      "n.fricoteaux@senat.fr",
      "p.mougenot@senat.fr"
    ],
    "senatrices": []
  },
  "Allier": {
    "deputes": [
      "jorys.bovet@assemblee-nationale.fr",
      "nicolas.ray@assemblee-nationale.fr",
      "yannick.monnet@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "b.rojouan@senat.fr",
      "c.malhuret@senat.fr"
    ],
    "senatrices": []
  },
  "Alpes-Maritimes": {
    "deputes": [
      "bernard.chaix@assemblee-nationale.fr",
      "cyril.tribuiani@assemblee-nationale.fr",
      "eric.ciotti@assemblee-nationale.fr",
      "eric.pauget@assemblee-nationale.fr",
      "gabriel.tomatis@assemblee-nationale.fr",
      "lionel.tivoli@assemblee-nationale.fr"
    ],
    "deputees": [
      "alexandra.martin@assemblee-nationale.fr",
      "christelle.dintorni@assemblee-nationale.fr",
      "michele.tabarot@assemblee-nationale.fr"
    ],
    "senateurs": [
      "jm.delia@senat.fr",
      "l.castillo@senat.fr"
    ],
    "senatrices": [
      "a.borchio-fontimp@senat.fr",
      "d.estrosi-sassone@senat.fr",
      "g.frontoni@senat.fr"
    ]
  },
  "Alpes-de-Haute-Provence": {
    "deputes": [
      "christian.girard@assemblee-nationale.fr"
    ],
    "deputees": [
      "sophie.vaginay@assemblee-nationale.fr"
    ],
    "senateurs": [],
    "senatrices": []
  },
  "Ardennes": {
    "deputes": [
      "jean-luc.warsmann@assemblee-nationale.fr",
      "lionel.vuibert@assemblee-nationale.fr",
      "pierre.cordier@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "m.lamenie@senat.fr"
    ],
    "senatrices": [
      "e.joseph@senat.fr"
    ]
  },
  "Ardèche": {
    "deputes": [
      "fabrice.brun@assemblee-nationale.fr",
      "herve.saulignac@assemblee-nationale.fr",
      "vincent.trebuchet@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "m.darnaud@senat.fr"
    ],
    "senatrices": [
      "a.ventalon@senat.fr"
    ]
  },
  "Ariège": {
    "deputes": [],
    "deputees": [
      "audrey.abadie@assemblee-nationale.fr",
      "martine.froger@assemblee-nationale.fr"
    ],
    "senateurs": [
      "jj.michau@senat.fr"
    ],
    "senatrices": []
  },
  "Aube": {
    "deputes": [
      "jordan.guitton@assemblee-nationale.fr"
    ],
    "deputees": [
      "angelique.ranc@assemblee-nationale.fr"
    ],
    "senateurs": [],
    "senatrices": [
      "v.bazin-malgras@senat.fr",
      "v.paoli-gagin@senat.fr"
    ]
  },
  "Aude": {
    "deputes": [
      "edouard.jordan@assemblee-nationale.fr",
      "frederic.falcon@assemblee-nationale.fr",
      "julien.rancoule@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "s.pla@senat.fr"
    ],
    "senatrices": [
      "c.faucon-mejean@senat.fr"
    ]
  },
  "Aveyron": {
    "deputes": [
      "jean-francois.rousset@assemblee-nationale.fr",
      "laurent.alexandre@assemblee-nationale.fr"
    ],
    "deputees": [
      "pauline.cestrieres@assemblee-nationale.fr"
    ],
    "senateurs": [
      "a.marc@senat.fr",
      "jc.anglars@senat.fr"
    ],
    "senatrices": []
  },
  "Bas-Rhin": {
    "deputes": [
      "charles.sitzenstuhl@assemblee-nationale.fr",
      "emmanuel.fernandes@assemblee-nationale.fr",
      "patrick.hetzel@assemblee-nationale.fr",
      "theo.bernhardt@assemblee-nationale.fr",
      "thierry.sother@assemblee-nationale.fr",
      "vincent.thiebaut@assemblee-nationale.fr"
    ],
    "deputees": [
      "francoise.buffet@assemblee-nationale.fr",
      "louise.morel@assemblee-nationale.fr",
      "sandra.regol@assemblee-nationale.fr"
    ],
    "senateurs": [
      "m.sene@senat.fr"
    ],
    "senatrices": [
      "e.schalck@senat.fr",
      "i.dollinger@senat.fr",
      "l.muller-bronn@senat.fr",
      "p.richardot@senat.fr"
    ]
  },
  "Bouches-du-Rhône": {
    "deputes": [
      "emmanuel.fouquart@assemblee-nationale.fr",
      "emmanuel.tache@assemblee-nationale.fr",
      "franck.allisio@assemblee-nationale.fr",
      "gerault.verny@assemblee-nationale.fr",
      "hendrik.davi@assemblee-nationale.fr",
      "jose.gonzalez@assemblee-nationale.fr",
      "laurent.lhardit@assemblee-nationale.fr",
      "manuel.bompard@assemblee-nationale.fr",
      "marc.pena@assemblee-nationale.fr",
      "olivier.fayssat@assemblee-nationale.fr",
      "romain.baubry@assemblee-nationale.fr",
      "romain.tonussi@assemblee-nationale.fr",
      "sebastien.delogu@assemblee-nationale.fr"
    ],
    "deputees": [
      "gisele.lelouis@assemblee-nationale.fr",
      "joelle.melin@assemblee-nationale.fr",
      "monique.griseti@assemblee-nationale.fr"
    ],
    "senateurs": [
      "f.bravi@senat.fr",
      "g.benarroche@senat.fr",
      "j.bacchi@senat.fr",
      "r.muselier@senat.fr"
    ],
    "senatrices": [
      "b.devesa@senat.fr",
      "ma.carlotti@senat.fr",
      "mp.callet@senat.fr",
      "v.boyer@senat.fr"
    ]
  },
  "Calvados": {
    "deputes": [
      "arthur.delaporte@assemblee-nationale.fr",
      "bertrand.bouyx@assemblee-nationale.fr",
      "christophe.blanchet@assemblee-nationale.fr",
      "jeremie.patrier-leitus@assemblee-nationale.fr",
      "joel.bruneau@assemblee-nationale.fr"
    ],
    "deputees": [
      "elisabeth.borne@assemblee-nationale.fr"
    ],
    "senateurs": [
      "f.aubey@senat.fr"
    ],
    "senatrices": [
      "c.feret@senat.fr",
      "s.delaprovote@senat.fr",
      "s.vermeillet@senat.fr"
    ]
  },
  "Cantal": {
    "deputes": [
      "jean-yves.bony@assemblee-nationale.fr",
      "vincent.descoeur@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "b.delcros@senat.fr",
      "b.sido@senat.fr",
      "s.sautarel@senat.fr"
    ],
    "senatrices": []
  },
  "Charente": {
    "deputes": [
      "rene.pilato@assemblee-nationale.fr"
    ],
    "deputees": [
      "caroline.colombier@assemblee-nationale.fr",
      "sandra.marsaud@assemblee-nationale.fr"
    ],
    "senateurs": [
      "f.bonhomme@senat.fr",
      "f.bonneau@senat.fr"
    ],
    "senatrices": [
      "n.bonnefoy@senat.fr"
    ]
  },
  "Charente-Maritime": {
    "deputes": [
      "benoit.biteau@assemblee-nationale.fr",
      "fabrice.barusseau@assemblee-nationale.fr",
      "pascal.markowsky@assemblee-nationale.fr"
    ],
    "deputees": [
      "sabine.gervais@assemblee-nationale.fr"
    ],
    "senateurs": [
      "c.plassard@senat.fr",
      "m.vallet@senat.fr"
    ],
    "senatrices": [
      "c.imbert@senat.fr"
    ]
  },
  "Cher": {
    "deputes": [
      "emmanuel.riotte@assemblee-nationale.fr",
      "francois.cormier-bouligeon@assemblee-nationale.fr",
      "nicolas.sansu@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "l.kervran@senat.fr",
      "s.rhimini@senat.fr"
    ],
    "senatrices": []
  },
  "Corrèze": {
    "deputes": [
      "francois.hollande@assemblee-nationale.fr"
    ],
    "deputees": [
      "frederique.meunier@assemblee-nationale.fr"
    ],
    "senateurs": [
      "j.bounie@senat.fr",
      "p.coste@senat.fr"
    ],
    "senatrices": []
  },
  "Corse-du-Sud": {
    "deputes": [
      "laurent.marcangeli@assemblee-nationale.fr",
      "paul-andre.colombani@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "jj.panunzi@senat.fr"
    ],
    "senatrices": []
  },
  "Creuse": {
    "deputes": [
      "bartolome.lenoir@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "b.labar@senat.fr",
      "jj.lozach@senat.fr"
    ],
    "senatrices": []
  },
  "Côte-d'Or": {
    "deputes": [
      "hubert.brigand@assemblee-nationale.fr",
      "pierre.pribetich@assemblee-nationale.fr",
      "rene.lioret@assemblee-nationale.fr"
    ],
    "deputees": [
      "catherine.hervieu@assemblee-nationale.fr",
      "oceane.godard@assemblee-nationale.fr"
    ],
    "senateurs": [
      "a.houpert@senat.fr",
      "f.rebsamen@senat.fr"
    ],
    "senatrices": [
      "ac.loisier@senat.fr"
    ]
  },
  "Côtes-d'Armor": {
    "deputes": [
      "corentin.lefur@assemblee-nationale.fr",
      "eric.bothorel@assemblee-nationale.fr",
      "mickael.cosson@assemblee-nationale.fr"
    ],
    "deputees": [
      "chantal.bouloux@assemblee-nationale.fr",
      "murielle.lepvraud@assemblee-nationale.fr"
    ],
    "senateurs": [
      "a.cadec@senat.fr",
      "g.lahellec@senat.fr"
    ],
    "senatrices": [
      "a.le-houerou@senat.fr"
    ]
  },
  "Deux-Sèvres": {
    "deputes": [
      "bastien.marchive@assemblee-nationale.fr",
      "jean-marie.fievet@assemblee-nationale.fr"
    ],
    "deputees": [
      "delphine.batho@assemblee-nationale.fr"
    ],
    "senateurs": [
      "p.mouiller@senat.fr"
    ],
    "senatrices": [
      "mp.missioux@senat.fr"
    ]
  },
  "Dordogne": {
    "deputes": [
      "sebastien.peytavie@assemblee-nationale.fr",
      "serge.muller@assemblee-nationale.fr"
    ],
    "deputees": [
      "florence.joubert@assemblee-nationale.fr",
      "nadine.lechon@assemblee-nationale.fr"
    ],
    "senateurs": [
      "s.merillou@senat.fr"
    ],
    "senatrices": [
      "mc.varaillas@senat.fr"
    ]
  },
  "Doubs": {
    "deputes": [
      "eric.liegeon@assemblee-nationale.fr",
      "laurent.croizier@assemblee-nationale.fr",
      "matthieu.bloch@assemblee-nationale.fr"
    ],
    "deputees": [
      "dominique.voynet@assemblee-nationale.fr",
      "geraldine.grangier@assemblee-nationale.fr"
    ],
    "senateurs": [
      "a.marthey@senat.fr",
      "j.grosperrin@senat.fr",
      "jf.longeot@senat.fr"
    ],
    "senatrices": []
  },
  "Drôme": {
    "deputes": [
      "paul.christophle@assemblee-nationale.fr",
      "thibaut.monnier@assemblee-nationale.fr"
    ],
    "deputees": [
      "lisette.pollet@assemblee-nationale.fr",
      "marie.pochon@assemblee-nationale.fr"
    ],
    "senateurs": [
      "f.brunet@senat.fr"
    ],
    "senatrices": [
      "mp.mouton@senat.fr",
      "n.nieson@senat.fr"
    ]
  },
  "Essonne": {
    "deputes": [
      "antoine.leaument@assemblee-nationale.fr",
      "berenger.cernon@assemblee-nationale.fr",
      "jerome.guedj@assemblee-nationale.fr",
      "paul.midy@assemblee-nationale.fr",
      "steevy.gustave@assemblee-nationale.fr"
    ],
    "deputees": [
      "claire.lejeune@assemblee-nationale.fr",
      "farida.amrani@assemblee-nationale.fr",
      "julie.ozenne@assemblee-nationale.fr",
      "marie-pierre.rixain@assemblee-nationale.fr",
      "nathalie.daconceicaocarvalho@assemblee-nationale.fr"
    ],
    "senateurs": [
      "p.ouzoulias@senat.fr",
      "v.delahaye@senat.fr"
    ],
    "senatrices": [
      "c.belrhiti@senat.fr"
    ]
  },
  "Eure": {
    "deputes": [
      "kevin.mauvieux@assemblee-nationale.fr",
      "philippe.brun@assemblee-nationale.fr",
      "timothee.houssin@assemblee-nationale.fr"
    ],
    "deputees": [
      "christine.loir@assemblee-nationale.fr",
      "katiana.levavasseur@assemblee-nationale.fr"
    ],
    "senateurs": [
      "f.duche@senat.fr",
      "h.maurey@senat.fr"
    ],
    "senatrices": [
      "k.pluchet@senat.fr"
    ]
  },
  "Eure-et-Loir": {
    "deputes": [
      "eric.gerard@assemblee-nationale.fr",
      "guillaume.kasbarian@assemblee-nationale.fr",
      "philippe.vigier@assemblee-nationale.fr"
    ],
    "deputees": [
      "christelle.minard@assemblee-nationale.fr"
    ],
    "senateurs": [
      "a.de-montgolfier@senat.fr",
      "a.robin@senat.fr",
      "e.capus@senat.fr"
    ],
    "senatrices": [
      "v.quentin@senat.fr"
    ]
  },
  "Finistère": {
    "deputes": [
      "didier.legac@assemblee-nationale.fr",
      "erwan.balanant@assemblee-nationale.fr",
      "pierre-yves.cadalen@assemblee-nationale.fr"
    ],
    "deputees": [
      "annaig.lemeur@assemblee-nationale.fr",
      "graziella.melchior@assemblee-nationale.fr",
      "liliana.tanguy@assemblee-nationale.fr",
      "melanie.thomin@assemblee-nationale.fr",
      "sandrine.lefeur@assemblee-nationale.fr"
    ],
    "senateurs": [
      "m.canevet@senat.fr",
      "p.leclerc@senat.fr",
      "r.dantec@senat.fr"
    ],
    "senatrices": [
      "am.nedelec@senat.fr",
      "f.dadkhah@senat.fr",
      "n.havet@senat.fr"
    ]
  },
  "Français établis hors de France": {
    "deputes": [
      "benoit.larrouquis@assemblee-nationale.fr",
      "christopher.weissberg@assemblee-nationale.fr",
      "frederic.petit@assemblee-nationale.fr",
      "karim.bencheikh@assemblee-nationale.fr",
      "marc.ferracci@assemblee-nationale.fr",
      "pieyre-alexandre.anglade@assemblee-nationale.fr",
      "vincent.caure@assemblee-nationale.fr"
    ],
    "deputees": [
      "amelia.lakrafi@assemblee-nationale.fr",
      "anne.genetet@assemblee-nationale.fr",
      "caroline.yadan@assemblee-nationale.fr",
      "nathalie.coggia@assemblee-nationale.fr"
    ],
    "senateurs": [
      "b.dupont@senat.fr",
      "jl.ruelle@senat.fr",
      "o.cadic@senat.fr"
    ],
    "senatrices": [
      "e.renaud-garabedian@senat.fr",
      "h.conway-mouret@senat.fr",
      "m.ollivier@senat.fr",
      "m.vogel@senat.fr",
      "ma.rousselot@senat.fr",
      "o.richard@senat.fr",
      "s.briante-guillemont@senat.fr"
    ]
  },
  "Gard": {
    "deputes": [
      "alexandre.allegret-pilot@assemblee-nationale.fr",
      "nicolas.meizonnet@assemblee-nationale.fr",
      "pierre.meurin@assemblee-nationale.fr",
      "yoann.gillet@assemblee-nationale.fr"
    ],
    "deputees": [
      "catherine.dellongmeng@assemblee-nationale.fr",
      "laurence.gardet@assemblee-nationale.fr"
    ],
    "senateurs": [
      "d.bouad@senat.fr",
      "l.burgoa@senat.fr"
    ],
    "senatrices": [
      "s.josserand@senat.fr"
    ]
  },
  "Gers": {
    "deputes": [
      "david.taupiac@assemblee-nationale.fr",
      "jean-rene.cazeneuve@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "a.duffourg@senat.fr"
    ],
    "senatrices": [
      "c.rolando@senat.fr"
    ]
  },
  "Gironde": {
    "deputes": [
      "alain.david@assemblee-nationale.fr",
      "loic.prudhomme@assemblee-nationale.fr",
      "nicolas.thierry@assemblee-nationale.fr",
      "sebastien.saint-pasteur@assemblee-nationale.fr"
    ],
    "deputees": [
      "alexandra.martin.gironde@assemblee-nationale.fr",
      "marie-sophie.bernadeau@assemblee-nationale.fr",
      "marie.recalde@assemblee-nationale.fr",
      "mathilde.feld@assemblee-nationale.fr",
      "pascale.got@assemblee-nationale.fr",
      "sophie.mette@assemblee-nationale.fr",
      "sophie.panonacle@assemblee-nationale.fr"
    ],
    "senateurs": [
      "h.gille@senat.fr",
      "j.breillat@senat.fr"
    ],
    "senatrices": [
      "c.bost@senat.fr",
      "e.diaz@senat.fr",
      "g.amouroux@senat.fr",
      "n.delattre@senat.fr"
    ]
  },
  "Guadeloupe": {
    "deputes": [
      "christian.baptiste@assemblee-nationale.fr",
      "elie.califer@assemblee-nationale.fr",
      "max.mathiasin@assemblee-nationale.fr",
      "olivier.serva@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "v.lurel@senat.fr"
    ],
    "senatrices": [
      "s.nadille@senat.fr"
    ]
  },
  "Guyane": {
    "deputes": [
      "davy.rimane@assemblee-nationale.fr",
      "jean-victor.castor@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "r.alexandre@senat.fr",
      "r.persaud@senat.fr"
    ],
    "senatrices": []
  },
  "Haut-Rhin": {
    "deputes": [
      "bruno.fuchs@assemblee-nationale.fr",
      "didier.lemaire@assemblee-nationale.fr",
      "hubert.ott@assemblee-nationale.fr",
      "olivier.becht@assemblee-nationale.fr",
      "raphael.schellenberger@assemblee-nationale.fr"
    ],
    "deputees": [
      "brigitte.klinkert@assemblee-nationale.fr"
    ],
    "senateurs": [
      "b.huin@senat.fr",
      "c.klinger@senat.fr",
      "l.haye@senat.fr"
    ],
    "senatrices": [
      "s.drexler@senat.fr"
    ]
  },
  "Haute-Corse": {
    "deputes": [
      "francois-xavier.ceccoli@assemblee-nationale.fr",
      "michel.castellani@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "pt.parigi@senat.fr"
    ],
    "senatrices": [
      "s.silvani@senat.fr"
    ]
  },
  "Haute-Garonne": {
    "deputes": [
      "arnaud.simion@assemblee-nationale.fr",
      "christophe.bex@assemblee-nationale.fr",
      "francois.piquemal@assemblee-nationale.fr",
      "hadrien.clouet@assemblee-nationale.fr",
      "jacques.oberti@assemblee-nationale.fr",
      "jean-francois.portarrieu@assemblee-nationale.fr",
      "joel.aviragnet@assemblee-nationale.fr"
    ],
    "deputees": [
      "anne.stambach-terrenoir@assemblee-nationale.fr",
      "christine.arrighi@assemblee-nationale.fr",
      "corinne.vignon@assemblee-nationale.fr"
    ],
    "senateurs": [
      "m.pere@senat.fr",
      "p.medevielle@senat.fr",
      "t.suaud@senat.fr"
    ],
    "senatrices": [
      "b.micouleau@senat.fr",
      "c.bourcier@senat.fr",
      "l.josende@senat.fr",
      "m.gasto-oustric@senat.fr"
    ]
  },
  "Haute-Loire": {
    "deputes": [
      "jean-pierre.vigier@assemblee-nationale.fr",
      "laurent.wauquiez@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "l.duplomb@senat.fr",
      "o.cigolotti@senat.fr"
    ],
    "senatrices": []
  },
  "Haute-Marne": {
    "deputes": [
      "christophe.bentz@assemblee-nationale.fr"
    ],
    "deputees": [
      "laurence.robert-dehault@assemblee-nationale.fr"
    ],
    "senateurs": [],
    "senatrices": [
      "l.darcos@senat.fr"
    ]
  },
  "Haute-Savoie": {
    "deputes": [
      "antoine.valentin@assemblee-nationale.fr",
      "xavier.roseren@assemblee-nationale.fr"
    ],
    "deputees": [
      "anne-cecile.violland@assemblee-nationale.fr",
      "daniele.carteron@assemblee-nationale.fr",
      "veronique.riotton@assemblee-nationale.fr",
      "virginie.duby-muller@assemblee-nationale.fr"
    ],
    "senateurs": [
      "c.pellevat@senat.fr",
      "l.herve@senat.fr",
      "t.mohamed-soilihi@senat.fr"
    ],
    "senatrices": [
      "s.noel@senat.fr"
    ]
  },
  "Haute-Saône": {
    "deputes": [
      "antoine.villedieu@assemblee-nationale.fr",
      "emeric.salmon@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "d.doussot@senat.fr",
      "o.rietmann@senat.fr"
    ],
    "senatrices": []
  },
  "Haute-Vienne": {
    "deputes": [
      "damien.maudet@assemblee-nationale.fr",
      "stephane.delautrette@assemblee-nationale.fr"
    ],
    "deputees": [
      "manon.meunier@assemblee-nationale.fr"
    ],
    "senateurs": [
      "c.redon-sarrazy@senat.fr",
      "jy.roux@senat.fr"
    ],
    "senatrices": [
      "i.briquet@senat.fr"
    ]
  },
  "Hautes-Alpes": {
    "deputes": [],
    "deputees": [
      "marie-jose.allemand@assemblee-nationale.fr",
      "valerie.rossi@assemblee-nationale.fr"
    ],
    "senateurs": [
      "jm.arnaud@senat.fr"
    ],
    "senatrices": []
  },
  "Hautes-Pyrénées": {
    "deputes": [
      "denis.fegne@assemblee-nationale.fr"
    ],
    "deputees": [
      "sylvie.ferrer@assemblee-nationale.fr"
    ],
    "senateurs": [],
    "senatrices": [
      "m.carrere@senat.fr",
      "v.artigalas@senat.fr"
    ]
  },
  "Hauts-de-Seine": {
    "deputes": [
      "aurelien.saintoul@assemblee-nationale.fr",
      "christophe.mongardien@assemblee-nationale.fr",
      "gabriel.attal@assemblee-nationale.fr",
      "philippe.juvin@assemblee-nationale.fr",
      "pierre.cazeneuve@assemblee-nationale.fr",
      "thomas.lam@assemblee-nationale.fr"
    ],
    "deputees": [
      "carole.guillerm@assemblee-nationale.fr",
      "celine.calvez@assemblee-nationale.fr",
      "constance.legrip@assemblee-nationale.fr",
      "elisabeth.demaistre@assemblee-nationale.fr",
      "elsa.faucillon@assemblee-nationale.fr",
      "prisca.thevenot@assemblee-nationale.fr",
      "sabrina.sebaihi@assemblee-nationale.fr"
    ],
    "senateurs": [
      "h.marseille@senat.fr",
      "r.karoutchi@senat.fr",
      "x.iacovelli@senat.fr"
    ],
    "senatrices": [
      "g.senee@senat.fr",
      "md.aeschlimann@senat.fr"
    ]
  },
  "Hérault": {
    "deputes": [
      "benoit.gilhet@assemblee-nationale.fr",
      "bernard.chaumeil@assemblee-nationale.fr",
      "charles.alloncle@assemblee-nationale.fr",
      "jean-louis.roumegas@assemblee-nationale.fr",
      "julien.gabarron@assemblee-nationale.fr",
      "sylvain.carriere@assemblee-nationale.fr"
    ],
    "deputees": [
      "fanny.dombrecoste@assemblee-nationale.fr",
      "nathalie.oziol@assemblee-nationale.fr",
      "stephanie.galzy@assemblee-nationale.fr"
    ],
    "senateurs": [
      "h.bourgi@senat.fr",
      "j.francis@senat.fr"
    ],
    "senatrices": [
      "i.florennes@senat.fr",
      "j.freche@senat.fr",
      "m.bouquin@senat.fr"
    ]
  },
  "Ille-et-Vilaine": {
    "deputes": [
      "jean-luc.bourgeaux@assemblee-nationale.fr",
      "mickael.bouloux@assemblee-nationale.fr",
      "thierry.benoit@assemblee-nationale.fr",
      "tristan.lahais@assemblee-nationale.fr"
    ],
    "deputees": [
      "christine.lenabour@assemblee-nationale.fr",
      "claudia.rouaux@assemblee-nationale.fr",
      "marie.mesmeur@assemblee-nationale.fr",
      "mathilde.hignet@assemblee-nationale.fr"
    ],
    "senateurs": [
      "d.salmon@senat.fr",
      "n.belloir@senat.fr"
    ],
    "senatrices": [
      "as.patru@senat.fr",
      "s.robert@senat.fr"
    ]
  },
  "Indre": {
    "deputes": [
      "francois.jolivet@assemblee-nationale.fr"
    ],
    "deputees": [
      "alix.fruchon@assemblee-nationale.fr"
    ],
    "senateurs": [
      "r.blanchet@senat.fr"
    ],
    "senatrices": [
      "n.bellurot@senat.fr"
    ]
  },
  "Indre-et-Loire": {
    "deputes": [
      "charles.fournier@assemblee-nationale.fr",
      "daniel.labaronne@assemblee-nationale.fr",
      "henri.alfandari@assemblee-nationale.fr",
      "laurent.baumel@assemblee-nationale.fr"
    ],
    "deputees": [
      "sabine.thillaye@assemblee-nationale.fr"
    ],
    "senateurs": [
      "pa.roiron@senat.fr",
      "v.louault@senat.fr"
    ],
    "senatrices": []
  },
  "Isère": {
    "deputes": [
      "alexis.jolly@assemblee-nationale.fr",
      "alim.latreche@assemblee-nationale.fr",
      "jeremie.iordanoff@assemblee-nationale.fr",
      "thierry.perez@assemblee-nationale.fr",
      "yannick.neuder@assemblee-nationale.fr"
    ],
    "deputees": [
      "cyrielle.chatelain@assemblee-nationale.fr",
      "elisa.martin@assemblee-nationale.fr",
      "hanane.mansouri@assemblee-nationale.fr",
      "marie-noelle.battistel@assemblee-nationale.fr",
      "sandrine.nosbe@assemblee-nationale.fr"
    ],
    "senateurs": [
      "d.michallet@senat.fr",
      "d.rambaud@senat.fr",
      "g.gontard@senat.fr"
    ],
    "senatrices": [
      "a.merle@senat.fr",
      "f.puissat@senat.fr"
    ]
  },
  "Jura": {
    "deputes": [],
    "deputees": [
      "danielle.brulebois@assemblee-nationale.fr",
      "justine.gruet@assemblee-nationale.fr",
      "marie-christine.dalloz@assemblee-nationale.fr"
    ],
    "senateurs": [
      "c.pernot@senat.fr"
    ],
    "senatrices": []
  },
  "Landes": {
    "deputes": [
      "boris.vallaud@assemblee-nationale.fr",
      "lionel.causse@assemblee-nationale.fr"
    ],
    "deputees": [
      "genevieve.darrieussecq@assemblee-nationale.fr"
    ],
    "senateurs": [
      "e.kerrouche@senat.fr"
    ],
    "senatrices": []
  },
  "Loir-et-Cher": {
    "deputes": [
      "christophe.marion@assemblee-nationale.fr",
      "marc.fesneau@assemblee-nationale.fr",
      "roger.chudeau@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "jl.brault@senat.fr"
    ],
    "senatrices": []
  },
  "Loire": {
    "deputes": [
      "antoine.vermorel@assemblee-nationale.fr",
      "emmanuel.mandon@assemblee-nationale.fr",
      "jean-yves.bonnefoy@assemblee-nationale.fr",
      "pierrick.courbon@assemblee-nationale.fr"
    ],
    "deputees": [
      "andree.taurinya@assemblee-nationale.fr",
      "sylvie.bonnet@assemblee-nationale.fr"
    ],
    "senateurs": [
      "h.reynaud@senat.fr",
      "pj.rochette@senat.fr"
    ],
    "senatrices": [
      "c.cukierman@senat.fr"
    ]
  },
  "Loire-Atlantique": {
    "deputes": [
      "andy.kerbrat@assemblee-nationale.fr",
      "fabrice.roussel@assemblee-nationale.fr",
      "jean-claude.raux@assemblee-nationale.fr",
      "jean-michel.brard@assemblee-nationale.fr",
      "karim.benbrahim@assemblee-nationale.fr",
      "matthias.tavel@assemblee-nationale.fr"
    ],
    "deputees": [
      "julie.laernoes@assemblee-nationale.fr",
      "sandrine.josso@assemblee-nationale.fr",
      "segolene.amiot@assemblee-nationale.fr",
      "sophie.errante@assemblee-nationale.fr"
    ],
    "senateurs": [
      "p.grosvalet@senat.fr",
      "t.meignen@senat.fr"
    ],
    "senatrices": [
      "j.guidez@senat.fr",
      "k.daniel@senat.fr",
      "l.garnier@senat.fr",
      "mp.bessin-guerin@senat.fr"
    ]
  },
  "Loiret": {
    "deputes": [
      "anthony.brosse@assemblee-nationale.fr",
      "emmanuel.duplessy@assemblee-nationale.fr",
      "richard.ramos@assemblee-nationale.fr",
      "thomas.menage@assemblee-nationale.fr"
    ],
    "deputees": [
      "constance.depelichy@assemblee-nationale.fr",
      "marie-philippe.lubet@assemblee-nationale.fr"
    ],
    "senateurs": [
      "c.chaillou@senat.fr",
      "jp.corbisez@senat.fr",
      "m.laugier@senat.fr"
    ],
    "senatrices": []
  },
  "Lot": {
    "deputes": [
      "aurelien.pradie@assemblee-nationale.fr",
      "christophe.proenca@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "jm.vayssouze-faure@senat.fr",
      "r.daubet@senat.fr"
    ],
    "senatrices": []
  },
  "Lot-et-Garonne": {
    "deputes": [
      "michel.lauzzana@assemblee-nationale.fr"
    ],
    "deputees": [
      "emeline.rey@assemblee-nationale.fr",
      "helene.laporte@assemblee-nationale.fr"
    ],
    "senateurs": [
      "d.ros@senat.fr",
      "m.masset@senat.fr"
    ],
    "senatrices": [
      "c.bonfanti-dossat@senat.fr"
    ]
  },
  "Lozère": {
    "deputes": [],
    "deputees": [
      "sophie.pantel@assemblee-nationale.fr"
    ],
    "senateurs": [],
    "senatrices": [
      "g.pantel@senat.fr"
    ]
  },
  "Maine-et-Loire": {
    "deputes": [
      "denis.masseglia@assemblee-nationale.fr",
      "francois.gernigon@assemblee-nationale.fr"
    ],
    "deputees": [
      "anne-laure.blin@assemblee-nationale.fr",
      "laetitia.saint-paul@assemblee-nationale.fr",
      "nicole.dubre-chirat@assemblee-nationale.fr",
      "patricia.maussion@assemblee-nationale.fr",
      "stella.dupont@assemblee-nationale.fr"
    ],
    "senateurs": [
      "g.blanc@senat.fr",
      "r.le-gleut@senat.fr"
    ],
    "senatrices": [
      "m.lubin@senat.fr"
    ]
  },
  "Manche": {
    "deputes": [
      "bertrand.sorre@assemblee-nationale.fr",
      "philippe.gosselin@assemblee-nationale.fr",
      "stephane.travert@assemblee-nationale.fr"
    ],
    "deputees": [
      "anna.pic@assemblee-nationale.fr"
    ],
    "senateurs": [
      "d.margueritte@senat.fr",
      "s.fagnen@senat.fr"
    ],
    "senatrices": [
      "b.gosselin@senat.fr"
    ]
  },
  "Marne": {
    "deputes": [
      "charles.decourson@assemblee-nationale.fr",
      "maxime.michelet@assemblee-nationale.fr",
      "xavier.albertini@assemblee-nationale.fr"
    ],
    "deputees": [
      "laure.miller@assemblee-nationale.fr",
      "lise.magnier@assemblee-nationale.fr"
    ],
    "senateurs": [
      "c.bruyen@senat.fr"
    ],
    "senatrices": []
  },
  "Martinique": {
    "deputes": [
      "jean-philippe.nilor@assemblee-nationale.fr",
      "jiovanny.william@assemblee-nationale.fr",
      "marcellin.nadeau@assemblee-nationale.fr"
    ],
    "deputees": [
      "beatrice.bellay@assemblee-nationale.fr"
    ],
    "senateurs": [
      "f.buval@senat.fr",
      "y.chantrel@senat.fr"
    ],
    "senatrices": [
      "c.conconne@senat.fr"
    ]
  },
  "Mayenne": {
    "deputes": [
      "guillaume.garot@assemblee-nationale.fr",
      "yannick.favennec@assemblee-nationale.fr"
    ],
    "deputees": [
      "geraldine.bannier@assemblee-nationale.fr"
    ],
    "senateurs": [
      "g.chevrollier@senat.fr"
    ],
    "senatrices": [
      "e.doineau@senat.fr"
    ]
  },
  "Mayotte": {
    "deputes": [],
    "deputees": [
      "anchya.bamana@assemblee-nationale.fr",
      "estelle.youssouffa@assemblee-nationale.fr"
    ],
    "senateurs": [
      "s.omar-oili@senat.fr"
    ],
    "senatrices": []
  },
  "Meurthe-et-Moselle": {
    "deputes": [
      "anthony.boulogne@assemblee-nationale.fr",
      "dominique.potier@assemblee-nationale.fr",
      "frederic.weber@assemblee-nationale.fr",
      "stephane.hablot@assemblee-nationale.fr",
      "thibault.bazin@assemblee-nationale.fr"
    ],
    "deputees": [
      "estelle.mercier@assemblee-nationale.fr"
    ],
    "senateurs": [
      "f.menonville@senat.fr",
      "jf.husson@senat.fr",
      "o.jacquin@senat.fr",
      "p.boileau@senat.fr"
    ],
    "senatrices": []
  },
  "Meuse": {
    "deputes": [
      "maxime.amblard@assemblee-nationale.fr"
    ],
    "deputees": [
      "florence.goulet@assemblee-nationale.fr"
    ],
    "senateurs": [],
    "senatrices": [
      "c.herzog@senat.fr",
      "j.antoine@senat.fr"
    ]
  },
  "Morbihan": {
    "deputes": [
      "damien.girard@assemblee-nationale.fr",
      "jean-michel.jacques@assemblee-nationale.fr",
      "jimmy.pahun@assemblee-nationale.fr",
      "michel.criaud@assemblee-nationale.fr",
      "paul.molac@assemblee-nationale.fr"
    ],
    "deputees": [
      "nicole.lepeih@assemblee-nationale.fr"
    ],
    "senateurs": [
      "d.theophile@senat.fr",
      "s.uzenat@senat.fr",
      "y.bleunven@senat.fr"
    ],
    "senatrices": []
  },
  "Moselle": {
    "deputes": [
      "alexandre.loubet@assemblee-nationale.fr",
      "belkhir.belhaddad@assemblee-nationale.fr",
      "jerome.end@assemblee-nationale.fr",
      "kevin.pfeffer@assemblee-nationale.fr",
      "laurent.jacobelli@assemblee-nationale.fr",
      "ludovic.mendes@assemblee-nationale.fr",
      "pascal.jenft@assemblee-nationale.fr"
    ],
    "deputees": [
      "isabelle.rauch@assemblee-nationale.fr",
      "nathalie.colin-oesterle@assemblee-nationale.fr"
    ],
    "senateurs": [
      "jm.mizzon@senat.fr",
      "k.khalife@senat.fr",
      "m.weber@senat.fr"
    ],
    "senatrices": [
      "as.romagny@senat.fr"
    ]
  },
  "Nièvre": {
    "deputes": [
      "julien.guibert@assemblee-nationale.fr"
    ],
    "deputees": [
      "perrine.goulet@assemblee-nationale.fr"
    ],
    "senateurs": [
      "p.joly@senat.fr"
    ],
    "senatrices": [
      "n.sollogoub@senat.fr"
    ]
  },
  "Nord": {
    "deputes": [
      "alexandre.dufosset@assemblee-nationale.fr",
      "aurelien.lecoq@assemblee-nationale.fr",
      "guillaume.florquin@assemblee-nationale.fr",
      "jean-pierre.bataille@assemblee-nationale.fr",
      "jean.bodart@assemblee-nationale.fr",
      "matthieu.marchio@assemblee-nationale.fr",
      "michael.taverne@assemblee-nationale.fr",
      "pierre.marle@assemblee-nationale.fr",
      "roger.vicot@assemblee-nationale.fr",
      "sebastien.chenu@assemblee-nationale.fr",
      "sebastien.huyghe@assemblee-nationale.fr",
      "thierry.tesson@assemblee-nationale.fr",
      "ugo.bernalicis@assemblee-nationale.fr",
      "vincent.ledoux@assemblee-nationale.fr"
    ],
    "deputees": [
      "brigitte.liso@assemblee-nationale.fr",
      "charlotte.parmentier-lecocq@assemblee-nationale.fr",
      "felicie.gerard@assemblee-nationale.fr",
      "sandra.delannoy@assemblee-nationale.fr",
      "sheherazade.bentorki@assemblee-nationale.fr",
      "valerie.letard@assemblee-nationale.fr",
      "violette.spillebout@assemblee-nationale.fr"
    ],
    "senateurs": [
      "a.basquin@senat.fr",
      "d.wattebled@senat.fr",
      "f.dhersin@senat.fr",
      "g.cambier@senat.fr",
      "j.hochart@senat.fr",
      "mp.daubresse@senat.fr",
      "o.henno@senat.fr",
      "p.kanner@senat.fr"
    ],
    "senatrices": [
      "a.linkenheld@senat.fr",
      "m.greaume@senat.fr",
      "mc.lermytte@senat.fr"
    ]
  },
  "Nouvelle-Calédonie": {
    "deputes": [
      "emmanuel.tjibaou@assemblee-nationale.fr",
      "nicolas.metzdorf@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "g.naturel@senat.fr",
      "rw.xowie@senat.fr"
    ],
    "senatrices": []
  },
  "Oise": {
    "deputes": [
      "alexandre.sabatou@assemblee-nationale.fr",
      "david.magnier@assemblee-nationale.fr",
      "fredericpierre.vos@assemblee-nationale.fr",
      "michel.guiniot@assemblee-nationale.fr",
      "philippe.ballard@assemblee-nationale.fr"
    ],
    "deputees": [
      "claire.marais-beuil@assemblee-nationale.fr",
      "veronique.ludmann@assemblee-nationale.fr"
    ],
    "senateurs": [
      "e.courtial@senat.fr",
      "o.paccaud@senat.fr"
    ],
    "senatrices": [
      "l.rossignol@senat.fr"
    ]
  },
  "Orne": {
    "deputes": [
      "thierry.liger@assemblee-nationale.fr"
    ],
    "deputees": [
      "cendrine.chaze@assemblee-nationale.fr",
      "chantal.jourdan@assemblee-nationale.fr"
    ],
    "senateurs": [
      "o.bitz@senat.fr"
    ],
    "senatrices": [
      "n.goulet@senat.fr"
    ]
  },
  "Paris": {
    "deputes": [
      "aymeric.caron@assemblee-nationale.fr",
      "michel.barnier@assemblee-nationale.fr",
      "pouria.amirshahi@assemblee-nationale.fr",
      "rodrigo.arenas@assemblee-nationale.fr",
      "sylvain.maillard@assemblee-nationale.fr"
    ],
    "deputees": [
      "catherine.ibled@assemblee-nationale.fr",
      "celine.hervieu@assemblee-nationale.fr",
      "daniele.obono@assemblee-nationale.fr",
      "danielle.simonnet@assemblee-nationale.fr",
      "dorine.bregman@assemblee-nationale.fr",
      "emmanuelle.hoffman@assemblee-nationale.fr",
      "eva.sas@assemblee-nationale.fr",
      "josephine.missoffe@assemblee-nationale.fr",
      "lea.balage@assemblee-nationale.fr",
      "olivia.gregoire@assemblee-nationale.fr",
      "sandrine.rousseau@assemblee-nationale.fr",
      "sarah.legrain@assemblee-nationale.fr",
      "sophia.chikirou@assemblee-nationale.fr"
    ],
    "senateurs": [
      "b.jomier@senat.fr",
      "f.gay@senat.fr",
      "f.szpiner@senat.fr",
      "i.brossat@senat.fr",
      "r.feraud@senat.fr",
      "y.jadot@senat.fr"
    ],
    "senatrices": [
      "a.evren@senat.fr",
      "a.souyris@senat.fr",
      "c.brossel@senat.fr",
      "c.dumas@senat.fr",
      "mc.carrere-gee@senat.fr",
      "mp.delagontrie@senat.fr"
    ]
  },
  "Pas-de-Calais": {
    "deputes": [
      "antoine.golliot@assemblee-nationale.fr",
      "auguste.evrard@assemblee-nationale.fr",
      "bruno.bilde@assemblee-nationale.fr",
      "bruno.clavet@assemblee-nationale.fr",
      "emmanuel.blairy@assemblee-nationale.fr",
      "marc.defleurian@assemblee-nationale.fr",
      "philippe.fait@assemblee-nationale.fr",
      "thierry.frappe@assemblee-nationale.fr"
    ],
    "deputees": [
      "agnes.pannier-runacher@assemblee-nationale.fr",
      "caroline.parmentier@assemblee-nationale.fr",
      "christine.engrand@assemblee-nationale.fr",
      "marine.lepen@assemblee-nationale.fr"
    ],
    "senateurs": [
      "c.szczurek@senat.fr",
      "j.darras@senat.fr",
      "jf.rapin@senat.fr"
    ],
    "senatrices": [
      "a.gacquerre@senat.fr",
      "b.bourguignon@senat.fr",
      "c.apourceau-poly@senat.fr",
      "s.valente-le-hir@senat.fr"
    ]
  },
  "Polynésie Française": {
    "deputes": [
      "moerani.frebault@assemblee-nationale.fr"
    ],
    "deputees": [
      "mereana.reidarbelot@assemblee-nationale.fr",
      "nicole.sanquer@assemblee-nationale.fr"
    ],
    "senateurs": [
      "e.fritch@senat.fr"
    ],
    "senatrices": [
      "l.tetuanui@senat.fr"
    ]
  },
  "Puy-de-Dôme": {
    "deputes": [
      "julien.brugerolles@assemblee-nationale.fr",
      "nicolas.bonnet@assemblee-nationale.fr"
    ],
    "deputees": [
      "christine.piresbeaune@assemblee-nationale.fr",
      "delphine.lingemann@assemblee-nationale.fr",
      "marianne.maximi@assemblee-nationale.fr"
    ],
    "senateurs": [
      "e.gold@senat.fr",
      "jm.boyer@senat.fr",
      "s.piednoir@senat.fr"
    ],
    "senatrices": [
      "m.canales@senat.fr"
    ]
  },
  "Pyrénées-Atlantiques": {
    "deputes": [
      "david.duizidou@assemblee-nationale.fr",
      "inaki.echaniz@assemblee-nationale.fr",
      "jean-paul.mattei@assemblee-nationale.fr",
      "peio.dufau@assemblee-nationale.fr"
    ],
    "deputees": [
      "colette.capdevielle@assemblee-nationale.fr",
      "josy.poueyto@assemblee-nationale.fr"
    ],
    "senateurs": [
      "m.brisson@senat.fr"
    ],
    "senatrices": [
      "d.saint-pe@senat.fr",
      "f.espagnac@senat.fr"
    ]
  },
  "Pyrénées-Orientales": {
    "deputes": [],
    "deputees": [
      "anais.sabatini@assemblee-nationale.fr",
      "michele.martinez@assemblee-nationale.fr",
      "sandrine.dogor-such@assemblee-nationale.fr",
      "sophie.blanc@assemblee-nationale.fr"
    ],
    "senateurs": [
      "j.sol@senat.fr"
    ],
    "senatrices": []
  },
  "Rhône": {
    "deputes": [
      "abdelkader.lahmar@assemblee-nationale.fr",
      "alexandre.portier@assemblee-nationale.fr",
      "boris.tavernier@assemblee-nationale.fr",
      "cyrille.isaac-sibille@assemblee-nationale.fr",
      "idir.boumertit@assemblee-nationale.fr",
      "jean-luc.fugit@assemblee-nationale.fr",
      "jonathan.gery@assemblee-nationale.fr",
      "thomas.gassilloud@assemblee-nationale.fr"
    ],
    "deputees": [
      "anais.belouassa@assemblee-nationale.fr",
      "blandine.brocard@assemblee-nationale.fr",
      "marie-charlotte.garin@assemblee-nationale.fr",
      "melouka.hadjmimoune@assemblee-nationale.fr",
      "sandrine.runel@assemblee-nationale.fr",
      "tiffany.joncour@assemblee-nationale.fr"
    ],
    "senateurs": [
      "b.fialaire@senat.fr",
      "c.guilloteau@senat.fr",
      "g.amard@senat.fr",
      "jr.hugonet@senat.fr",
      "s.berard@senat.fr",
      "s.michel@senat.fr",
      "t.dossus@senat.fr"
    ],
    "senatrices": [
      "c.di-folco@senat.fr",
      "m.jourda@senat.fr"
    ]
  },
  "Réunion": {
    "deputes": [
      "frederic.maillot@assemblee-nationale.fr",
      "jean-hugues.ratenon@assemblee-nationale.fr",
      "joseph.riviere@assemblee-nationale.fr",
      "perceval.gaillard@assemblee-nationale.fr",
      "philippe.naillet@assemblee-nationale.fr"
    ],
    "deputees": [
      "emeline.kbidi@assemblee-nationale.fr",
      "karine.lebon@assemblee-nationale.fr"
    ],
    "senateurs": [
      "s.fouassin@senat.fr"
    ],
    "senatrices": [
      "a.belim@senat.fr",
      "e.corbiere-naminzo@senat.fr",
      "v.malet@senat.fr"
    ]
  },
  "Saint-Barthélemy et Saint-Martin": {
    "deputes": [
      "frantz.gumbs@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "d.gibbs@senat.fr"
    ],
    "senatrices": [
      "m.jacques@senat.fr"
    ]
  },
  "Saint-Pierre-et-Miquelon": {
    "deputes": [
      "stephane.lenormand@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [],
    "senatrices": [
      "a.girardin@senat.fr"
    ]
  },
  "Sarthe": {
    "deputes": [
      "eric.martineau@assemblee-nationale.fr",
      "jean-carles.grelier@assemblee-nationale.fr"
    ],
    "deputees": [
      "elise.leboucher@assemblee-nationale.fr",
      "julie.delpech@assemblee-nationale.fr",
      "marietta.karamanli@assemblee-nationale.fr"
    ],
    "senateurs": [
      "d.le-mener@senat.fr",
      "jg.paumier@senat.fr",
      "jp.vogel@senat.fr",
      "t.cozic@senat.fr"
    ],
    "senatrices": []
  },
  "Savoie": {
    "deputes": [
      "didier.padey@assemblee-nationale.fr",
      "jean-francois.coulomme@assemblee-nationale.fr",
      "vincent.rolland@assemblee-nationale.fr"
    ],
    "deputees": [
      "emilie.bonnivard@assemblee-nationale.fr"
    ],
    "senateurs": [
      "c.vial@senat.fr",
      "jc.tissot@senat.fr"
    ],
    "senatrices": [
      "m.berthet@senat.fr"
    ]
  },
  "Saône-et-Loire": {
    "deputes": [
      "aurelien.dutremble@assemblee-nationale.fr",
      "benjamin.dirx@assemblee-nationale.fr",
      "eric.michoux@assemblee-nationale.fr",
      "lionel.duparay@assemblee-nationale.fr"
    ],
    "deputees": [
      "josiane.corneloup@assemblee-nationale.fr"
    ],
    "senateurs": [
      "f.genet@senat.fr"
    ],
    "senatrices": [
      "marie.mercier@senat.fr",
      "p.matray@senat.fr"
    ]
  },
  "Seine-Maritime": {
    "deputes": [
      "edouard.benard@assemblee-nationale.fr",
      "gerard.leseul@assemblee-nationale.fr",
      "jean-paul.lecoq@assemblee-nationale.fr",
      "patrice.martin@assemblee-nationale.fr",
      "robert.lebourgeois@assemblee-nationale.fr"
    ],
    "deputees": [
      "agnes.firminlebodo@assemblee-nationale.fr",
      "alma.dufour@assemblee-nationale.fr",
      "annie.vidal@assemblee-nationale.fr",
      "florence.herouin-leautey@assemblee-nationale.fr",
      "marieagnes.poussier-winsback@assemblee-nationale.fr"
    ],
    "senateurs": [
      "b.coriton@senat.fr",
      "l.levasseur@senat.fr",
      "p.cuypers@senat.fr",
      "p.martin@senat.fr"
    ],
    "senatrices": [
      "a.canayer@senat.fr",
      "c.brulin@senat.fr",
      "c.morin-desailly@senat.fr"
    ]
  },
  "Seine-Saint-Denis": {
    "deputes": [
      "alexis.corbiere@assemblee-nationale.fr",
      "aly.diouara@assemblee-nationale.fr",
      "bastien.lachaud@assemblee-nationale.fr",
      "eric.coquerel@assemblee-nationale.fr",
      "jerome.legavre@assemblee-nationale.fr",
      "stephane.peu@assemblee-nationale.fr",
      "thomas.portes@assemblee-nationale.fr"
    ],
    "deputees": [
      "aurelie.trouve@assemblee-nationale.fr",
      "clementine.autain@assemblee-nationale.fr",
      "fatiha.kelouahachi@assemblee-nationale.fr",
      "nadege.abomangoli@assemblee-nationale.fr",
      "soumya.bourouaha@assemblee-nationale.fr"
    ],
    "senateurs": [
      "a.laouedj@senat.fr",
      "a.ziane@senat.fr",
      "v.capo-canellas@senat.fr"
    ],
    "senatrices": [
      "c.narassiguin@senat.fr"
    ]
  },
  "Seine-et-Marne": {
    "deputes": [
      "arnaud.bonnet@assemblee-nationale.fr",
      "arnaud.saint-martin@assemblee-nationale.fr",
      "frederic.valletoux@assemblee-nationale.fr",
      "jean-louis.thieriot@assemblee-nationale.fr",
      "julien.limongi@assemblee-nationale.fr",
      "maxime.laisney@assemblee-nationale.fr",
      "olivier.faure@assemblee-nationale.fr"
    ],
    "deputees": [
      "beatrice.roullaud@assemblee-nationale.fr",
      "celine.thiebault-martinez@assemblee-nationale.fr",
      "ersilia.soudais@assemblee-nationale.fr",
      "patricia.lemoine@assemblee-nationale.fr"
    ],
    "senateurs": [
      "a.durox@senat.fr",
      "l.vogel@senat.fr",
      "v.eble@senat.fr"
    ],
    "senatrices": [
      "a.chain-larche@senat.fr",
      "a.guhl@senat.fr",
      "m.margate@senat.fr"
    ]
  },
  "Somme": {
    "deputes": [
      "francois.ruffin@assemblee-nationale.fr",
      "jean-philippe.tanguy@assemblee-nationale.fr",
      "matthias.renault@assemblee-nationale.fr"
    ],
    "deputees": [
      "yael.menache@assemblee-nationale.fr",
      "zahia.hamdane@assemblee-nationale.fr"
    ],
    "senateurs": [
      "l.somon@senat.fr",
      "r.cardon@senat.fr",
      "s.demilly@senat.fr"
    ],
    "senatrices": [
      "c.lavarde@senat.fr"
    ]
  },
  "Tarn": {
    "deputes": [
      "jean.terlier@assemblee-nationale.fr",
      "philippe.bonnecarrere@assemblee-nationale.fr"
    ],
    "deputees": [
      "karen.erodi@assemblee-nationale.fr"
    ],
    "senateurs": [
      "p.folliot@senat.fr"
    ],
    "senatrices": [
      "ml.housseau@senat.fr"
    ]
  },
  "Tarn-et-Garonne": {
    "deputes": [
      "pierre-henri.carbonnel@assemblee-nationale.fr"
    ],
    "deputees": [
      "marine.hamelet@assemblee-nationale.fr"
    ],
    "senateurs": [
      "pa.levi@senat.fr"
    ],
    "senatrices": []
  },
  "Territoire de Belfort": {
    "deputes": [
      "guillaume.bigot@assemblee-nationale.fr",
      "ian.boucard@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "c.chevalier@senat.fr"
    ],
    "senatrices": []
  },
  "Val-d'Oise": {
    "deputes": [
      "arnaud.legall@assemblee-nationale.fr",
      "aurelien.tache@assemblee-nationale.fr",
      "benoit.blanchard@assemblee-nationale.fr",
      "carlosmartens.bilongo@assemblee-nationale.fr",
      "emmanuel.maurel@assemblee-nationale.fr",
      "paul.vannier@assemblee-nationale.fr",
      "romain.eskenazi@assemblee-nationale.fr"
    ],
    "deputees": [
      "anne.sicard@assemblee-nationale.fr",
      "ayda.hadizadeh@assemblee-nationale.fr",
      "gabrielle.cathala@assemblee-nationale.fr"
    ],
    "senateurs": [
      "a.bazin@senat.fr",
      "a.ouizille@senat.fr",
      "d.fargeot@senat.fr",
      "p.barros@senat.fr",
      "r.temal@senat.fr"
    ],
    "senatrices": [
      "j.eustache-brinio@senat.fr"
    ]
  },
  "Val-de-Marne": {
    "deputes": [
      "guillaume.gouffier-valente@assemblee-nationale.fr",
      "louis.boyard@assemblee-nationale.fr",
      "michel.herbillon@assemblee-nationale.fr",
      "nicolas.tryzna@assemblee-nationale.fr",
      "sylvain.berrios@assemblee-nationale.fr"
    ],
    "deputees": [
      "clemence.guette@assemblee-nationale.fr",
      "isabelle.santiago@assemblee-nationale.fr",
      "mathilde.panot@assemblee-nationale.fr",
      "maud.petit@assemblee-nationale.fr",
      "sandrine.lalanne@assemblee-nationale.fr",
      "sophie.taille-polian@assemblee-nationale.fr"
    ],
    "senateurs": [
      "a.mellouli@senat.fr",
      "c.cambon@senat.fr",
      "l.lafon@senat.fr",
      "p.savoldelli@senat.fr"
    ],
    "senatrices": [
      "mc.ciuntu@senat.fr"
    ]
  },
  "Var": {
    "deputes": [
      "philippe.lottiaux@assemblee-nationale.fr",
      "philippe.schreck@assemblee-nationale.fr",
      "stephane.rambaud@assemblee-nationale.fr",
      "yannick.chenevard@assemblee-nationale.fr"
    ],
    "deputees": [
      "isabelle.delyon@assemblee-nationale.fr",
      "julie.lechanteux@assemblee-nationale.fr",
      "laure.lavalette@assemblee-nationale.fr",
      "muriel.fiol@assemblee-nationale.fr"
    ],
    "senateurs": [
      "c.simon@senat.fr",
      "f.giletti@senat.fr"
    ],
    "senatrices": [
      "c.leroy@senat.fr",
      "f.dumont@senat.fr"
    ]
  },
  "Vaucluse": {
    "deputes": [
      "herve.delepinau@assemblee-nationale.fr",
      "raphael.arnault@assemblee-nationale.fr"
    ],
    "deputees": [
      "benedicte.auzanot@assemblee-nationale.fr",
      "catherine.rimbert@assemblee-nationale.fr",
      "marie-france.lorho@assemblee-nationale.fr"
    ],
    "senateurs": [
      "jb.blanc@senat.fr"
    ],
    "senatrices": [
      "d.santoni@senat.fr"
    ]
  },
  "Vendée": {
    "deputes": [
      "dominique.paillat@assemblee-nationale.fr",
      "philippe.latombe@assemblee-nationale.fr",
      "pierre.henriet@assemblee-nationale.fr",
      "stephane.buchou@assemblee-nationale.fr"
    ],
    "deputees": [
      "veronique.besse@assemblee-nationale.fr"
    ],
    "senateurs": [
      "b.retailleau@senat.fr",
      "m.de-rugy@senat.fr"
    ],
    "senatrices": [
      "a.billon@senat.fr"
    ]
  },
  "Vienne": {
    "deputes": [
      "nicolas.turquois@assemblee-nationale.fr",
      "pascal.lecamp@assemblee-nationale.fr",
      "sacha.houlie@assemblee-nationale.fr"
    ],
    "deputees": [
      "lisa.belluco@assemblee-nationale.fr"
    ],
    "senateurs": [
      "b.belin@senat.fr"
    ],
    "senatrices": [
      "mj.bellamy@senat.fr"
    ]
  },
  "Vosges": {
    "deputes": [
      "christophe.naegelen@assemblee-nationale.fr",
      "gaetan.dussausaye@assemblee-nationale.fr",
      "sebastien.humbert@assemblee-nationale.fr",
      "stephane.viry@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "cedric.perrin@senat.fr",
      "d.gremillet@senat.fr",
      "j.hingray@senat.fr"
    ],
    "senatrices": [
      "f.blatrix-contat@senat.fr"
    ]
  },
  "Wallis-et-Futuna": {
    "deputes": [
      "mikaele.seo@assemblee-nationale.fr"
    ],
    "deputees": [],
    "senateurs": [
      "l.tukumuli@senat.fr"
    ],
    "senatrices": []
  },
  "Yonne": {
    "deputes": [
      "daniel.grenon@assemblee-nationale.fr",
      "julien.odoul@assemblee-nationale.fr"
    ],
    "deputees": [
      "sophie-laurence.roy@assemblee-nationale.fr"
    ],
    "senateurs": [
      "b.pillefer@senat.fr",
      "h.saury@senat.fr",
      "jb.lemoyne@senat.fr"
    ],
    "senatrices": [
      "d.verien@senat.fr"
    ]
  },
  "Yvelines": {
    "deputes": [
      "aurelien.rousseau@assemblee-nationale.fr",
      "benjamin.lucas@assemblee-nationale.fr",
      "charles.rodwell@assemblee-nationale.fr",
      "karl.olive@assemblee-nationale.fr",
      "laurent.mazaury@assemblee-nationale.fr"
    ],
    "deputees": [
      "anne-sophie.ronceret@assemblee-nationale.fr",
      "anne.bergantz@assemblee-nationale.fr",
      "beatrice.piron@assemblee-nationale.fr",
      "dieynaba.diop@assemblee-nationale.fr",
      "marie.lebec@assemblee-nationale.fr",
      "natalia.pouzyreff@assemblee-nationale.fr",
      "yael.braun-pivet@assemblee-nationale.fr"
    ],
    "senateurs": [
      "g.larcher@senat.fr",
      "m.levrier@senat.fr"
    ],
    "senatrices": [
      "m.de-cidrac@senat.fr",
      "s.primas@senat.fr"
    ]
  }
};

/* =========================================================
   >>> ÉTAPE 2 : COLLEZ ICI VOS 4 TEXTES MODÈLES
   Variables : {{prenom}} {{nom}} {{departement}} {{email}}
   Les retours à la ligne s'écrivent \n
   ========================================================= */
const MODELES = {
  deputes: {
    libelle: "Écrire aux députés",
    objet: "Contrats S06 et S10 : message d’un(e) électeur(trice) ({{departement}})",
    corps: "Monsieur le Député,\n\nJe me permets de vous interpeller en tant qu’électeur(trice) dans votre département ({{departement}}) et producteur(trice) photovoltaïque, sympathisant(e) de l’association GPPEP (16 000 adhérents, première association de producteurs résidentiels en France) et BDPV (1800 adhérents).\n\nUne décision inacceptable\n\nLe gouvernement a annoncé le 25 novembre 2026 la résiliation unilatérale et anticipée de l’ensemble des contrats S06 et S10 dès 2027.\nAprès avoir ciblé les seules installations de plus de 250 kWc, l’exécutif a finalement choisi de sacrifier tous les producteurs, y compris les particuliers et petits producteurs.\nEn novembre 2027, plus de 157 000 foyers verront leur contrat signé avec la République purement et simplement remis en cause.\nLa signature de l’État ne vaut-elle donc plus rien ?\n\nUne trahison de la confiance des citoyens\n\nIl y a plus de dix ans, nous avons répondu à l’appel des pouvoirs publics pour lancer la filière solaire.\nNous avons pris des risques financiers, nous nous sommes endettés sur des années, uniquement parce que nous avions confiance en la parole de l’État et en un engagement ferme sur 20 ans.\nAujourd’hui, l’État se comporte comme un mauvais payeur qui déchire ses propres contrats en cours d’exécution.\nSi la parole publique n’a plus aucune valeur, qui investira demain dans la rénovation thermique, les pompes à chaleur ou le solaire sur injonction du gouvernement ?\n\nLes citoyens ne doivent pas payer les erreurs de l’administration\n\nL’argument juridique avancé est révoltant : il s’agirait de corriger l’absence de notification initiale de ces aides à Bruxelles.\nAutrement dit, parce que l’État a commis une faute administrative il y a 15 ou 20 ans, ce sont les ménages de bonne foi qui en paieraient l’addition.\nQuant à la pseudo-compensation forfaitaire évoquée sous le régime européen de minimis, elle est dérisoire : elle ne couvrira ni la perte de revenus légitime, ni les crédits que certains foyers remboursent encore.\n\nVotre responsabilité est engagée\n\nLes citoyens ne sont pas des variables d’ajustement budgétaire.\nEn tant que parlementaire, vous êtes garant du respect des engagements de la Nation et de la protection des citoyens contre l’arbitraire de l’exécutif.\nJe vous demande donc fermement de :\n\n- voter contre cette résiliation généralisée des contrats S06 et S10 ;\n- refuser cette atteinte inacceptable à la sécurité juridique des contrats ;\n- exiger l’exclusion totale des installations de moins de 100 kWc de ce texte.\n\nSoyez assuré que les 157 000 foyers concernés suivront avec la plus grande attention le positionnement de leurs élus sur ce dossier.\nDans l’attente d’une prise de position claire de votre part, je vous prie d’agréer, Monsieur le Député, l’expression de mes salutations vigilantes."
  },
  deputees: {
    libelle: "Écrire aux députées",
    objet: "Contrats S06 et S10 : message d’un(e) électeur(trice) ({{departement}})",
    corps: "Madame la Députée,\n\nJe me permets de vous interpeller en tant qu’électeur(trice) dans votre département ({{departement}}) et producteur(trice) photovoltaïque, sympathisant(e) de l’association GPPEP (16 000 adhérents, première association de producteurs résidentiels en France) et BDPV (1800 adhérents).\n\nUne décision inacceptable\n\nLe gouvernement a annoncé le 25 novembre 2026 la résiliation unilatérale et anticipée de l’ensemble des contrats S06 et S10 dès 2027.\nAprès avoir ciblé les seules installations de plus de 250 kWc, l’exécutif a finalement choisi de sacrifier tous les producteurs, y compris les particuliers et petits producteurs.\nEn novembre 2027, plus de 157 000 foyers verront leur contrat signé avec la République purement et simplement remis en cause.\nLa signature de l’État ne vaut-elle donc plus rien ?\n\nUne trahison de la confiance des citoyens\n\nIl y a plus de dix ans, nous avons répondu à l’appel des pouvoirs publics pour lancer la filière solaire.\nNous avons pris des risques financiers, nous nous sommes endettés sur des années, uniquement parce que nous avions confiance en la parole de l’État et en un engagement ferme sur 20 ans.\nAujourd’hui, l’État se comporte comme un mauvais payeur qui déchire ses propres contrats en cours d’exécution.\nSi la parole publique n’a plus aucune valeur, qui investira demain dans la rénovation thermique, les pompes à chaleur ou le solaire sur injonction du gouvernement ?\n\nLes citoyens ne doivent pas payer les erreurs de l’administration\n\nL’argument juridique avancé est révoltant : il s’agirait de corriger l’absence de notification initiale de ces aides à Bruxelles.\nAutrement dit, parce que l’État a commis une faute administrative il y a 15 ou 20 ans, ce sont les ménages de bonne foi qui en paieraient l’addition.\nQuant à la pseudo-compensation forfaitaire évoquée sous le régime européen de minimis, elle est dérisoire : elle ne couvrira ni la perte de revenus légitime, ni les crédits que certains foyers remboursent encore.\n\nVotre responsabilité est engagée\n\nLes citoyens ne sont pas des variables d’ajustement budgétaire.\nEn tant que parlementaire, vous êtes garante du respect des engagements de la Nation et de la protection des citoyens contre l’arbitraire de l’exécutif.\nJe vous demande donc fermement de :\n\n- voter contre cette résiliation généralisée des contrats S06 et S10 ;\n- refuser cette atteinte inacceptable à la sécurité juridique des contrats ;\n- exiger l’exclusion totale des installations de moins de 100 kWc de ce texte.\n\nSoyez assurée que les 157 000 foyers concernés suivront avec la plus grande attention le positionnement de leurs élus sur ce dossier.\nDans l’attente d’une prise de position claire de votre part, je vous prie d’agréer, Madame la Députée, l’expression de mes salutations vigilantes."
  },
  senateurs: {
    libelle: "Écrire aux sénateurs",
    objet: "Contrats S06 et S10 : message d’un(e) électeur(trice) ({{departement}})",
    corps: "Monsieur le Sénateur,\n\nJe me permets de vous interpeller en tant qu’électeur(trice) dans votre département ({{departement}}) et producteur(trice) photovoltaïque, sympathisant(e) de l’association GPPEP (16 000 adhérents, première association de producteurs résidentiels en France) et BDPV (1800 adhérents).\n\nUne décision inacceptable\n\nLe gouvernement a annoncé le 25 novembre 2026 la résiliation unilatérale et anticipée de l’ensemble des contrats S06 et S10 dès 2027.\nAprès avoir ciblé les seules installations de plus de 250 kWc, l’exécutif a finalement choisi de sacrifier tous les producteurs, y compris les particuliers et petits producteurs.\nEn novembre 2027, plus de 157 000 foyers verront leur contrat signé avec la République purement et simplement remis en cause.\nLa signature de l’État ne vaut-elle donc plus rien ?\n\nUne trahison de la confiance des citoyens\n\nIl y a plus de dix ans, nous avons répondu à l’appel des pouvoirs publics pour lancer la filière solaire.\nNous avons pris des risques financiers, nous nous sommes endettés sur des années, uniquement parce que nous avions confiance en la parole de l’État et en un engagement ferme sur 20 ans.\nAujourd’hui, l’État se comporte comme un mauvais payeur qui déchire ses propres contrats en cours d’exécution.\nSi la parole publique n’a plus aucune valeur, qui investira demain dans la rénovation thermique, les pompes à chaleur ou le solaire sur injonction du gouvernement ?\n\nLes citoyens ne doivent pas payer les erreurs de l’administration\n\nL’argument juridique avancé est révoltant : il s’agirait de corriger l’absence de notification initiale de ces aides à Bruxelles.\nAutrement dit, parce que l’État a commis une faute administrative il y a 15 ou 20 ans, ce sont les ménages de bonne foi qui en paieraient l’addition.\nQuant à la pseudo-compensation forfaitaire évoquée sous le régime européen de minimis, elle est dérisoire : elle ne couvrira ni la perte de revenus légitime, ni les crédits que certains foyers remboursent encore.\n\nVotre responsabilité est engagée\n\nLes citoyens ne sont pas des variables d’ajustement budgétaire.\nEn tant que parlementaire, vous êtes garant du respect des engagements de la Nation et de la protection des citoyens contre l’arbitraire de l’exécutif.\nJe vous demande donc fermement de :\n\n- voter contre cette résiliation généralisée des contrats S06 et S10 ;\n- refuser cette atteinte inacceptable à la sécurité juridique des contrats ;\n- exiger l’exclusion totale des installations de moins de 100 kWc de ce texte.\n\nSoyez assuré que les 157 000 foyers concernés suivront avec la plus grande attention le positionnement de leurs élus sur ce dossier.\nDans l’attente d’une prise de position claire de votre part, je vous prie d’agréer, Monsieur le Sénateur, l’expression de mes salutations vigilantes."
  },
  senatrices: {
    libelle: "Écrire aux sénatrices",
    objet: "Contrats S06 et S10 : message d’un(e) électeur(trice) ({{departement}})",
    corps: "Madame la Sénatrice,\n\nJe me permets de vous interpeller en tant qu’électeur(trice) dans votre département ({{departement}}) et producteur(trice) photovoltaïque, sympathisant(e) de l’association GPPEP (16 000 adhérents, première association de producteurs résidentiels en France) et BDPV (1800 adhérents).\n\nUne décision inacceptable\n\nLe gouvernement a annoncé le 25 novembre 2026 la résiliation unilatérale et anticipée de l’ensemble des contrats S06 et S10 dès 2027.\nAprès avoir ciblé les seules installations de plus de 250 kWc, l’exécutif a finalement choisi de sacrifier tous les producteurs, y compris les particuliers et petits producteurs.\nEn novembre 2027, plus de 157 000 foyers verront leur contrat signé avec la République purement et simplement remis en cause.\nLa signature de l’État ne vaut-elle donc plus rien ?\n\nUne trahison de la confiance des citoyens\n\nIl y a plus de dix ans, nous avons répondu à l’appel des pouvoirs publics pour lancer la filière solaire.\nNous avons pris des risques financiers, nous nous sommes endettés sur des années, uniquement parce que nous avions confiance en la parole de l’État et en un engagement ferme sur 20 ans.\nAujourd’hui, l’État se comporte comme un mauvais payeur qui déchire ses propres contrats en cours d’exécution.\nSi la parole publique n’a plus aucune valeur, qui investira demain dans la rénovation thermique, les pompes à chaleur ou le solaire sur injonction du gouvernement ?\n\nLes citoyens ne doivent pas payer les erreurs de l’administration\n\nL’argument juridique avancé est révoltant : il s’agirait de corriger l’absence de notification initiale de ces aides à Bruxelles.\nAutrement dit, parce que l’État a commis une faute administrative il y a 15 ou 20 ans, ce sont les ménages de bonne foi qui en paieraient l’addition.\nQuant à la pseudo-compensation forfaitaire évoquée sous le régime européen de minimis, elle est dérisoire : elle ne couvrira ni la perte de revenus légitime, ni les crédits que certains foyers remboursent encore.\n\nVotre responsabilité est engagée\n\nLes citoyens ne sont pas des variables d’ajustement budgétaire.\nEn tant que parlementaire, vous êtes garante du respect des engagements de la Nation et de la protection des citoyens contre l’arbitraire de l’exécutif.\nJe vous demande donc fermement de :\n\n- voter contre cette résiliation généralisée des contrats S06 et S10 ;\n- refuser cette atteinte inacceptable à la sécurité juridique des contrats ;\n- exiger l’exclusion totale des installations de moins de 100 kWc de ce texte.\n\nSoyez assurée que les 157 000 foyers concernés suivront avec la plus grande attention le positionnement de leurs élus sur ce dossier.\nDans l’attente d’une prise de position claire de votre part, je vous prie d’agréer, Madame la Sénatrice, l’expression de mes salutations vigilantes."
  }
};

/* Signature ajoutée AUTOMATIQUEMENT à la fin de chaque email.
   Modifiable (ex. retirer {{email}} ou la ligne « Habitant(e) de… »). */
const SIGNATURE = "\n\n{{prenom}} {{nom}}\nÉlecteur(trice) – Sympathisant(e) GPPEP et BDPV\n{{email}}";

/* =========================================================
   3) CODE (pas besoin d'y toucher)
   ========================================================= */
const $ = id => document.getElementById(id);
const overlay = $("overlay");

Object.keys(DATA).sort().forEach(d => {
  const o = document.createElement("option");
  o.value = o.textContent = d;
  $("dept").appendChild(o);
});

function remplir(txt, v) {
  return txt.replace(/\{\{(\w+)\}\}/g, (_, k) => v[k] ?? "");
}

function ouvrir() {
  $("formulaire").style.display = "block";
  $("resultats").style.display = "none";
  $("erreur").textContent = "";
  overlay.classList.add("open");
  $("prenom").focus();
}
function fermer() { overlay.classList.remove("open"); }

$("ouvrir").onclick = ouvrir;
$("fermer1").onclick = fermer;
$("fermer2").onclick = fermer;
overlay.addEventListener("click", e => { if (e.target === overlay) fermer(); });
document.addEventListener("keydown", e => { if (e.key === "Escape") fermer(); });

$("valider").onclick = () => {
  const v = {
    prenom: $("prenom").value.trim(),
    nom: $("nom").value.trim(),
    email: $("email").value.trim(),
    departement: $("dept").value
  };
  if (!v.prenom || !v.nom || !v.departement || !v.email) {
    $("erreur").textContent = "Merci de remplir tous les champs.";
    return;
  }
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v.email)) {
    $("erreur").textContent = "L’adresse email n’est pas valide.";
    return;
  }

  const conteneur = $("liens");
  conteneur.innerHTML = "";

  Object.keys(MODELES).forEach(cle => {
    const adresses = (DATA[v.departement][cle] || []).filter(Boolean);
    if (!adresses.length) return;               // liste vide : pas de bouton
    const m = MODELES[cle];
    // Lien Gmail (navigateur) : authuser = compte Gmail à utiliser s'il est déjà connecté
    const url = "https://mail.google.com/mail/?view=cm&fs=1"
      + "&authuser=" + encodeURIComponent(v.email)
      + "&to=" + encodeURIComponent(adresses.join(","))
      + "&su=" + encodeURIComponent(remplir(m.objet, v))
      + "&body=" + encodeURIComponent(remplir(m.corps + SIGNATURE, v));
    const a = document.createElement("a");
    a.href = url;
    a.target = "_blank";
    a.rel = "noopener";
    a.className = "btn";
    a.textContent = m.libelle;
    conteneur.appendChild(a);
  });

  if (!conteneur.children.length) {
    conteneur.textContent = "Aucun contact n’est renseigné pour ce département.";
  }
  $("formulaire").style.display = "none";
  $("resultats").style.display = "block";
};
</script>
</body>
</html>
ding contact-elus ok.html…]()

- Cela ouvre une fenêtre , il faut cliquer sur MA PAGE 
- remplir les champs demandés
- cliquer sur la case "Ecrire aux députés"
  
<img width="381" height="699" alt="image" src="https://github.com/user-attachments/assets/449564f4-cf5c-48e2-966e-30235621d178" />

- Ceci ouvre votre Email, appelle le texte et les Emails des élus 
Il n'y a plus qu'à "envoyer"
Donc idem pour députées, sénateurs, sénatrices
Cordialement
