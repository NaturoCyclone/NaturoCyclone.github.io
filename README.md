<!DOCTYPE html>
<html lang="fr-FR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Géry Théron – Hygiénisme & Médecine Intégrative</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Segoe UI', Arial, sans-serif; color: #333; line-height: 1.6; }
    a { color: #5c95c2; text-decoration: none; transition: color 0.3s; }
    a:hover { text-decoration: underline; color: #4a7fa8; }

    .top-bar { background: #f5f5f5; padding: 8px 20px; display: flex; justify-content: center; gap: 30px; font-size: 14px; margin-bottom: 20px; }
    .top-bar a:hover { text-decoration: none; font-weight: bold; }

    .header { text-align: center; padding: 30px 20px; margin-bottom: 20px; }
    .header h1 { font-size: 32px; color: #2c3e50; letter-spacing: 2px; }
    .header p { font-size: 16px; color: #555; margin-top: 5px; }

    .menu { background: #fff; border-bottom: 2px solid #eee; padding: 0 20px; display: flex; justify-content: center; flex-wrap: wrap; margin-bottom: 20px; }
    .menu a { display: block; padding: 12px 18px; font-weight: 500; color: #333; }
    .menu a:hover { background: #f0f7ff; color: #5c95c2; text-decoration: none; }

    .hero { background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), #5c95c2; color: #fff; text-align: center; padding: 80px 20px; margin-bottom: 40px; }
    .hero h1 { font-size: 36px; margin-bottom: 10px; }
    .hero p { font-size: 18px; opacity: 0.9; }

    section { padding: 60px 20px; max-width: 1100px; margin: 0 auto; }
    section:nth-child(even) { background: #f9f9f9; max-width: 100%; }
    section:nth-child(even) > div { max-width: 1100px; margin: 0 auto; }
    h2 { font-size: 26px; margin-bottom: 25px; color: #2c3e50; }
    h3 { font-size: 20px; margin: 20px 0 12px; }
    p, li { margin-bottom: 12px; }
    ul, ol { padding-left: 20px; }
    blockquote { border-left: 3px solid #5c95c2; padding-left: 15px; margin: 20px 0; color: #555; font-style: italic; }

    .cards { display: flex; gap: 20px; flex-wrap: wrap; margin: 25px 0; }
    .card { flex: 1; min-width: 280px; background: #fff; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); padding: 30px; text-align: center; }
    .card h3 { margin-bottom: 10px; }
    .card ul { text-align: left; }

    .forfaits { display: flex; gap: 20px; flex-wrap: wrap; margin: 25px 0; }
    .forfait { flex: 1; min-width: 280px; background: #fff; border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); padding: 25px; }
    .forfait h3 { color: #5c95c2; margin-bottom: 10px; }
    .forfait .prix { font-size: 24px; font-weight: bold; color: #2c3e50; margin: 10px 0; }

    .table-axes { width: 100%; border-collapse: collapse; margin: 20px 0; }
    .table-axes th, .table-axes td { border: 1px solid #ddd; padding: 12px 14px; text-align: left; }
    .table-axes th { background: #5c95c2; color: #fff; }
    .table-axes tr:nth-child(even) { background: #f9f9f9; }

    .nlsa-box { background: #f0f7ff; border-radius: 8px; padding: 30px; margin: 25px 0; border-left: 4px solid #5c95c2; }
    .nlsa-box h3 { margin-top: 0; }

    .fonctions-list { display: flex; flex-wrap: wrap; gap: 10px; margin: 20px 0; }
    .fonctions-list span { background: #f0f7ff; border: 1px solid #5c95c2; border-radius: 20px; padding: 6px 16px; font-size: 14px; color: #2c3e50; }

    .cta { text-align: center; margin: 40px 0; }
    .cta a { background: #5c95c2; color: #fff; padding: 12px 30px; border-radius: 6px; font-size: 18px; font-weight: bold; display: inline-block; transition: background 0.3s, transform 0.2s; }
    .cta a:hover { background: #4a7fa8; text-decoration: none; transform: translateY(-2px); }

    .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; }
    .contact-grid h3 { color: #5c95c2; }

    footer { background: #2c3e50; color: #fff; text-align: center; padding: 40px 20px; margin-top: 40px; }
    footer p { margin-bottom: 10px; }
    footer a { color: #ccc; margin: 0 10px; }
    footer a:hover { color: #fff; text-decoration: none; }

    #backtotop { position: fixed; bottom: 20px; right: 20px; background: #5c95c2; color: #fff; border: none; border-radius: 50%; width: 45px; height: 45px; font-size: 20px; cursor: pointer; display: none; transition: opacity 0.3s, transform 0.2s; z-index: 1000; }
    #backtotop:hover { opacity: 0.8; transform: scale(1.1); }

    @media (max-width: 768px) {
      .top-bar { flex-direction: column; gap: 5px; align-items: center; }
      .menu { flex-direction: column; }
      .contact-grid { grid-template-columns: 1fr; }
      .hero h1 { font-size: 24px; }
      .forfaits { flex-direction: column; }
    }
  </style>
</head>
<body>

  <!-- TOP BAR -->
  <div class="top-bar">
    <span>📍 61 rue de la Vallée, 27200 VERNON</span>
    <span>✉️ <a href="mailto:naturocyclone@hotmail.com">naturocyclone@hotmail.com</a></span>
  </div>

  <!-- HEADER -->
  <div class="header">
    <h1>NATUROCYCLONE</h1>
    <p>Stimuler vos capacités d'autoguérison</p>
  </div>

  <!-- MENU -->
  <nav class="menu">
    <a href="#accueil">Accueil</a>
    <a href="#qui-suis-je">Qui suis-je ?</a>
    <a href="#sante-fonctionnelle">Santé Fonctionnelle</a>
    <a href="#cyclone">NaturoCyclone</a>
    <a href="#contact">Contact</a>
  </nav>

  <!-- HERO -->
  <div class="hero" id="accueil">
    <h1>Cabinet d'Hygiénisme – Médecine Intégrative</h1>
    <p>Approche causale & Santé Fonctionnelle</p>
  </div>

  <!-- QUI SUIS-JE -->
  <section id="qui-suis-je">
    <div>
      <h2>Géry Théron</h2>
      <p>Praticien en hygiénisme naturel (evidence-based Naturalist). J'interviens en tant que thérapeute. Mon expertise vise les déterminants non médicamenteux de la santé : c'est le pont entre la médecine conventionnelle (qui traite la maladie) et votre quotidien (gestion de votre hygiène de vie).</p>
      <p>Tendre vers l'identification de la cause du désordre, pragmatiquement et de façon individualisée, sera pour moi le levier de notre objectif : déterminer les actions optimisant votre santé.</p>
    </div>
  </section>

  <!-- NATUROCYCLONE -->
  <section id="cyclone">
    <div>
      <h2>NATUROCYCLONE</h2>
      <p>Que fait-on ici, on prépare un protocole personnalisé pour stimuler vos capacités d'auto-guérison. Ce protocole n'est pas un traitement, c'est une liste d'actions concrètes, élaborée avec vous.</p>
      <blockquote>Quand tu décides d'y aller, tu y vas à fond — mais la décision est 100 % à toi.</blockquote>
    </div>
  </section>

  <!-- COMMENT SE DÉROULE UNE CONSULTATION -->
  <section id="deroulement">
    <div>
      <h2>Comment se déroule une consultation ?</h2>
      <p>Tout commence par un bilan de vitalité approfondi : nous faisons le point sur votre mode de vie, votre alimentation, votre sommeil, votre niveau de stress, vos antécédents... Par la technologie de biorésonance nous récolterons des informations plus précises sur les structures biologiques de votre organisme (décompensation d'un organe par exemple). À partir de ce bilan, je construis avec vous un programme d'hygiène de vie personnalisé, réaliste et progressif, que nous ajustons au fil des séances.</p>
      <div class="cards">
        <div class="card">
          <h3>1ère consultation (1h30) — Cibler</h3>
          <ul>
            <li>Anamnèse complète : histoire de santé, alimentation, mode de vie, antécédents</li>
            <li>Identifier les dysfonctionnements</li>
            <li>Établir le plan d'action nutrition</li>
          </ul>
        </div>
        <div class="card">
          <h3>Séances de suivi (1h) — Ajuster</h3>
          <ul>
            <li>Scan NLS : localiser les entropies tissulaires</li>
            <li>Séance Biorésonance : ré-harmonisation des déséquilibres détectés (le coup de pouce)</li>
            <li>Ajustement du plan d'action nutrition et intégration d'habitudes "hygiéniques"</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- LES AXES DU PROTOCOLE -->
  <section id="axes-protocole">
    <div>
      <h2>Les axes traditionnels du protocole</h2>
      <table class="table-axes">
        <tr><th>Axe</th><th>Description</th></tr>
        <tr><td><strong>Retirer</strong></td><td>Couper la source toxinique. Identification et élimination de facteurs toxiques.</td></tr>
        <tr><td><strong>Libérer</strong></td><td>Désintoxication. Ciblage des émonctoires à stimuler sans sur-solliciter une cible défaillante.</td></tr>
        <tr><td><strong>Nourrir</strong></td><td>Combler les carences par des leviers naturels : alimentation, mouvements, respiration...</td></tr>
      </table>
    </div>
  </section>

  <!-- SANTÉ FONCTIONNELLE -->
  <section id="sante-fonctionnelle">
    <div>
      <h2>Pourquoi consulter en Santé Nutritionnelle et Fonctionnelle ?</h2>
      <p>Cette approche thérapeutique considère l'individu dans sa globalité — corps, esprit et environnement — et s'attache à remonter à la racine des déséquilibres plutôt qu'à les masquer. Si la médecine conventionnelle excelle dans le traitement des phases aiguës et des pathologies installées, la santé fonctionnelle explore les processus en amont, là où les désordres commencent avant de devenir maladie. En d'autres termes, nous allons identifier la racine d'un problème pour dégager des solutions efficaces.</p>
      <blockquote>« Il ne s'agit plus de soigner uniquement vos symptômes mais de vous accompagner dans l'optimisation de vos forces vives et dans vos capacités d'autorégulation ». </blockquote>
      <p>Votre corps possède des mécanismes de régulation et de réparation d'une puissance extraordinaire. La santé, au sens véritable du terme, n'est pas seulement l'absence de maladie : c'est un état dynamique de plénitude, de résilience et d'énergie que l'on cultive et entretient au quotidien.</p>
      <blockquote>Personne ne vous guérit. Ce pouvoir est le vôtre. Le protocole est un appui, une mise en condition favorable, pas un remède.
Le Protocole Cyclone n'est pas un dispositif médical. Il ne remplace ni un diagnostic, ni un traitement.
La consultation en santé fonctionnelle ne remplace pas un suivi ou un traitement médical.</blockquote>
    </div>
  </section>

  <!-- APPROCHE INTÉGRATIVE & HOLISTIQUE -->
  <section id="approche-integrative">
    <div>
      <h3>Approche intégrative & holistique</h3>
      <p>Chaque protocole est conçu pour s'articuler avec votre suivi médical existant, afin que l'ensemble forme une synergie cohérente plutôt qu'une juxtaposition de démarches. Prendre de la hauteur — corps, environnement, émotions, habitudes — permet d'esquisser un plan pertinent, adapté à la complexité de votre terrain.</p>
      <p>Le protocole est destiné, avant toute application, à se mettre en cohérence avec votre suivi médical habituel. Votre santé est souvent prise en charge par plusieurs professionnels. Cette multiplicité de praticiens peut avoir deux effets opposés : elle peut créer une belle synergie au service de votre santé, ou à l'inverse, des approches contradictoires peuvent s'annuler mutuellement et freiner votre progression.</p>
      <p>La clé réside donc dans la cohérence. Un suivi médical coordonné permet de transformer la complexité de votre prise en charge en une force collective, en une véritable synergie bienveillante.</p>

      <!-- ENCART NLS BIORÉSONANCE -->
      <div class="nlsa-box">
        <h3>Le Scan NLS – Biorésonance</h3>
        <p>Il me permet d'identifier des informations quant au niveau de déséquilibre dans les flux d'informations du corps, en comparant ce qui est enregistré lors d'une séance à une base de données.</p>
        <p>Concrètement, un signal électromagnétique faible est envoyé au cortex, qui émet un « bruit de réaction » permettant d'analyser l'entropie des tissus.</p>
        <p>Cet appareil de technologie de biorésonance permet de renseigner en fournissant des informations sur les structures biologiques et l'état énergétique de l'organisme. La méthode d'analyse par biorésonance magnétique est un diagnostic rapide, précis et non invasif.</p>
      </div>

      <h3>Les forfaits — Rythme de maturation</h3>
      <p>Deux façons d'aborder la maturation du protocole :</p>
      <div class="forfaits">
        <div class="forfait">
          <h3>TEMPÊTE</h3>
          <p><strong>Mode « vite vite »</strong></p>
          <p class="prix">85 €</p>
          <p>2 sessions espacées de quelques jours. Le prix de la 2ème session de suivi est inclue.</p>
          <p>Idéal si vous êtes prêt à mettre en place rapidement des habitudes favorables à votre santé</p>
        </div>
        <div class="forfait">
          <h3>OURAGAN</h3>
          <p><strong>Mode « médité »</strong></p>
          <p class="prix">130 €</p>
          <p>4 séances de maturation progressive par itérations. Chaque session affine le protocole et comprend une séance de Biorésonance.</p>
          <p>Idéal si vous voulez prendre le temps de baliser le chemin.</p>
        </div>
      </div>

      <div class="cta">
        <a href="https://calendly.com/naturocyclone/new-meeting" target="_blank" rel="noopener noreferrer">Prendre rendez-vous</a>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <div>
      <h2>Contact</h2>
      <div class="contact-grid">
        <div>
          <h3>À propos</h3>
          <p>Géry Théron</p>
          <p>📍 61 rue de la Vallée<br>27200 VERNON</p>
        </div>
        <div>
          <h3>Coordonnées</h3>
          <p>✉️ <a href="mailto:naturocyclone@hotmail.com">naturocyclone@hotmail.com</a></p>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <p>© 2026 Géry Théron – NaturoCyclone. Tous droits réservés.</p>
    <p><a href="/plan-du-site">Plan du site</a> | <a href="/mentions-legales">Mentions légales</a></p>
  </footer>

  <!-- BACK TO TOP -->
  <button id="backtotop" onclick="window.scrollTo({top:0,behavior:'smooth'})">↑</button>

  <script>
    const btn = document.getElementById('backtotop');
    window.addEventListener('scroll', () => {
      btn.style.display = window.scrollY > 400 ? 'block' : 'none';
    });
  </script>

</body>
</html>
