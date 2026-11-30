---
title: Output
description: Publications, preprints, and talks by Jan Pastorek.
tags:
  - graph-theory
  - graph-symmetry/partial-automorphism
  - asymmetric-graphs/conference-graph
  - graph-algorithms/parallel-algorithm
  - sparse-graph
  - algebra
---

<div class="topic-filter" role="group" aria-label="Filter by research theme">
<button type="button" class="topic-chip is-active" data-topic="all">All</button>
<button type="button" class="topic-chip" data-topic="alggraphs">Algebraic graph theory</button>
<button type="button" class="topic-chip" data-topic="graphs">Graph theory</button>
<button type="button" class="topic-chip" data-topic="aimath">AI for mathematics</button>
<button type="button" class="topic-chip" data-topic="ai">AI &amp; machine learning</button>
<button type="button" class="topic-chip" data-topic="complex">Complex systems</button>
<button type="button" class="topic-chip" data-topic="cogsci">Cognitive science</button>
</div>
<script>
(function () {
  var FILTERS = {
    alggraphs: {
      all: [
        { any: ["graphs", "graph-theory", "graph"] },
        { any: ["algebra", "symmetry", "symmetry-breaking", "automorphism", "monoid", "weisfeiler", "conference graph", "token graph", "fixing number"] }
      ]
    },
    graphs: {
      any: ["graphs", "graph-theory", "graph", "toroidal", "defective coloring", "girth", "cubic graph", "graph embedding", "fullerene"]
    },
    aimath: {
      any: ["aimath", "autographforge", "lean formalization", "automated graph theory", "conjectur"]
    },
    ai: {
      any: ["ai", "autographforge", "natural language processing", "artificial intelligence", "machine learning", "reinforcement learning"]
    },
    complex: {
      any: ["complex", "causal emergence", "social cohesion", "brain network", "emergent", "complex systems"]
    },
    cogsci: {
      any: ["cogsci", "cognitive science", "semantic primitive", "ernst mach", "word embedding"]
    }
  };
  var TAG_CLICK_MAP = {
    "graphs": "graphs",
    "graph-theory": "graphs",
    "algebra": "alggraphs",
    "symmetry": "alggraphs",
    "symmetry-breaking": "alggraphs",
    "aimath": "aimath",
    "ai": "ai",
    "complex": "complex",
    "cogsci": "cogsci"
  };
  function buildItem(el) {
    var tags = new Set();
    Array.prototype.forEach.call(el.querySelectorAll("a.tag-link"), function (a) {
      var slug = (a.dataset.slug || "").replace(/^tags\//, "");
      if (slug) { tags.add(slug); }
    });
    var text = (el.textContent || "").toLowerCase();
    var hashMatches = text.match(/#([a-z0-9_-]+)/g);
    if (hashMatches) {
      hashMatches.forEach(function (h) { tags.add(h.substring(1)); });
    }
    return { tags: tags, text: text };
  }
  function evalRule(rule, item) {
    if (Object.is(typeof rule, "string")) {
      return item.tags.has(rule) || item.text.indexOf(rule) >= 0;
    }
    if (rule.none && rule.none.some(function (r) { return evalRule(r, item); })) {
      return false;
    }
    if (rule.all && !rule.all.every(function (r) { return evalRule(r, item); })) {
      return false;
    }
    if (rule.any && !rule.any.some(function (r) { return evalRule(r, item); })) {
      return false;
    }
    return true;
  }
  function topicsOf(el) {
    var item = buildItem(el);
    var out = {};
    Object.keys(FILTERS).forEach(function (topic) {
      if (evalRule(FILTERS[topic], item)) {
        out[topic] = true;
      }
    });
    return out;
  }
  function setup() {
    var bar = document.querySelector(".topic-filter");
    if (!bar) { window.__topicGo = null; return; }
    var root = bar.closest("article") || document;
    var groups = [], current = null;
    Array.prototype.forEach.call(root.querySelectorAll("h3, p, li"), function (el) {
      if (el.closest(".topic-filter")) { return; }
      if (Object.is(el.tagName, "H3")) { current = { head: el, items: [] }; groups.push(current); return; }
      if (!current) { return; }
      if (el.closest("details")) { return; }
      if (Object.is(el.tagName, "P") && el.closest("li")) { return; }
      current.items.push({ el: el, topics: topicsOf(el) });
    });
    function apply(topic) {
      groups.forEach(function (g) {
        var shown = 0;
        g.items.forEach(function (it) {
          var vis = Object.is(topic, "all") || Boolean(it.topics[topic]);
          it.el.style.display = vis ? "" : "none";
          if (vis) { shown++; }
        });
        g.head.style.display = (!g.items.length || shown) ? "" : "none";
      });
      Array.prototype.forEach.call(bar.querySelectorAll(".topic-chip"), function (c) {
        c.classList.toggle("is-active", Object.is(c.dataset.topic, topic));
      });
      Array.prototype.forEach.call(root.querySelectorAll("a.tag-link"), function (a) {
        var slug = (a.dataset.slug || "").replace(/^tags\//, "");
        var targetTopic = TAG_CLICK_MAP[slug];
        var active = false;
        if (!Object.is(topic, "all")) {
          if (Object.is(slug, topic) || Object.is(targetTopic, topic)) { active = true; }
          if (Object.is(topic, "graphs") && (Object.is(slug, "graphs") || Object.is(slug, "algebra") || Object.is(targetTopic, "alggraphs"))) { active = true; }
          if (Object.is(topic, "alggraphs") && (Object.is(slug, "graphs") || Object.is(slug, "graph-theory"))) { active = true; }
        }
        a.classList.toggle("is-active", active);
      });
    }
    function go(t) {
      history.replaceState(null, "", Object.is(t, "all") ? location.pathname : location.pathname + "#topic-" + t);
      apply(t);
    }
    bar.onclick = function (e) {
      var c = e.target.closest(".topic-chip");
      if (c) { go(c.dataset.topic); }
    };
    window.__topicGo = go;
    var m = /#topic-([a-z]+)/.exec(location.hash);
    var initialTopic = m ? (FILTERS[m[1]] ? m[1] : TAG_CLICK_MAP[m[1]] || "all") : "all";
    apply(initialTopic);
  }
  if (!Object.is(document.readyState, "loading")) { setup(); } else { document.addEventListener("DOMContentLoaded", setup); }
  if (!window.__topicFilterNav) {
    window.__topicFilterNav = 1;
    document.addEventListener("nav", setup);
    document.addEventListener("click", function (e) {
      var a = e.target.closest && e.target.closest("a.tag-link");
      if (!a || !a.closest("article") || !window.__topicGo) { return; }
      var slug = (a.dataset.slug || "").replace(/^tags\//, "");
      var topic = TAG_CLICK_MAP[slug] || (FILTERS[slug] ? slug : null);
      if (!topic) { return; }
      e.preventDefault();
      e.stopImmediatePropagation();
      window.__topicGo(topic);
    }, true);
  }
})();
</script>

### peer-reviewed publications
Pastorek, J. (2026). "AutoGraphForge: Towards Automated Graph Theory Discovery." In ITAT 2026, Aachen: CEUR-WS, pp. 386-402. [PDF](https://ceur-ws.org/Vol-4323/paper32.pdf) . [arXiv:2609.03478](https://arxiv.org/abs/2609.03478) #ai #aimath #graphs 

Cingel, V., Jajcayová, T., Pastorek, J. (2024). "Partial automorphisms and level of symmetry of asymmetric graphs." In ITAT 2024, Aachen: CEUR-WS, pp. 162-170. [PDF](https://ceur-ws.org/Vol-3792/paper20.pdf) #graphs #algebra #complex #symmetry #symmetry-breaking

### preprints and manuscripts under review

Jajcayová, T., Pastorek, J. "Maximal asymmetric depth of graphs" #graphs #algebra #complex #symmetry #symmetry-breaking

Pastorek, J. "Extremal Asymmetric Depth of Planar Graphs and Hidden Near-Mirror Symmetries of IPR Fullerenes." Preprint: [arXiv:2609.02585](https://arxiv.org/abs/2609.02585) #graphs #algebra #complex #symmetry #symmetry-breaking

Lane, J., Puga-Gonzalez, I., Normann, R., Shults, L. R., Pastorek, J. (2024). "Emotional Contagion in Scandinavia during the COVID-19 Public Health Crisis." Preprint: [PsyArXiv, 10.31234/osf.io/9e5f7](https://osf.io/preprints/psyarxiv/9e5f7) #complex #cogsci #ai

Petruskova, J., Pastorek, J., Mucskova, L., Harazim, H., Stourac, P. "Facial Recognition–Based Artificial Intelligence Models for Difficult Airway Prediction: A Systematic Review." #ai 

### in preparation

Maceková, M., Pastorek, J., Soták, R., Švecová, D. "Four-colour defective colourings of toroidal graphs." #graphs

Jajcay, R., Jajcayová, T., Lekše, M., Pastorek, J. "Fixing number and bases of inverse monoids of partial automorphisms of graphs." #graphs #algebra #symmetry #symmetry-breaking

Pastorek, J., Jančár, V., Varchol, S. "AI-resistant conjectures." #aimath #ai #graphs
 
Jedlička, P., Pastorek, J., Varchola, J. "Causation and emergence in neuroscience from a dynamical complex systems perspective." #complex

Pastorek, J., Sarto-Jackson, I. "Austrian Roots of Cognitive Science: An Interdisciplinary Analysis of Ernst Mach's Contributions." #cogsci #complex #ai

### invited conference talks
- Pastorek, J. (2026). "Mathematical Enterprise: Automated Exploration and Discovery at Scale", Plenary presentation at [MatFyz Connections 2026](https://fmph.uniba.sk/microsites/connections-fmfi/connections/plenarne-prezentacie/#c162744), Comenius University in Bratislava, 25.11.2026 · [Book of Abstracts](https://conference.uniba.sk/event/5/book-of-abstracts.pdf#page=37), p. 29 #aimath #ai #graphs
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	OpenAI, Google DeepMind and Anthropic, along with their LLMs have undeniably demonstrated that math problem solving can be done at scale. Perhaps they will soon leave us no interesting open problems to work on. Yet, the true open frontier remains autonomous discovery, i.e., knowing which questions are worth asking in the first place. Left unconstrained, computational discovery systems do not fail by getting stuck. They fail by drowning researchers in an "avalanche of triviality," producing potentially millions of technically true but mathematically uninteresting statements. Can the search for interesting problems be automatized?
	
	We present results from our recent paper, where I introduce AutoGraphForge, a pipeline designed to autonomously hypothesize, refute, formalize, and verify conjectures in graph theory. The goal of this pipeline has been to find interesting conjectures that cannot be easily proved or disproved by such autonomous computational effort. To separate genuine mathematical interesting statements from combinatorial noise, the system couples counterexample-guided generation with a linear-programming novelty filter to eliminate consequences of a database of known theorems (knowledge base). It then subjects candidates to active counterexample search across hundreds of thousands of (extremal) graphs from our best graph-theoretical databases and by algorithms such as simulated annealing that modify graphs to find such counterexamples. The remaining statements are then exported to the Lean 4 proof assistant to be verified with the help of Lean automated theorem provers and LLMs. All partial results such as the effort spent and counterexamples are collected to help us look back and get insight. The hope is to get potentially interesting and somewhat computationally nontrivial statements worth further attention and research.
	
	Finally, we discuss what truly makes a mathematical question interesting.
	
	</details>

### talks on seminars by invitation
- Pastorek, J. (2026). Title to be announced, [Košický kombinatorický seminár](https://www.upjs.sk/prirodovedecka-fakulta/pracoviska/ustavy-pf/umat/vv/sem/kokos/), Košice, planned for 8.12.2026 #graphs
- Pastorek, J. (2026). "Hierarchy of Asymmetry of graphs", [Mirka Miller Combinatorics Webinar Series](http://combinatoricswiki.org/wiki/Mirka_Miller%27s_Combinatorics_Webinar_Series), 18.11.2026 #graphs #algebra #complex #symmetry #symmetry-breaking
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	Although nearly all graphs are asymmetric, i.e. lack nontrivial global automorphisms, they are rich in non-trivial local symmetries, which can be studied through partial automorphisms (isomorphisms between induced subgraphs). In this talk, we explore the extent of graph asymmetry using the measure of asymmetric depth, defined by the rank of the largest non-trivial partial automorphism.
	
	Among other results, we present a general lower bound for the asymmetric depth of any simple graph in terms of its order. We show that graphs achieving this bound must be conference graphs—strongly regular graphs with parameters $(n, (n-1)/2, (n-5)/4, (n-1)/4)$—which capture the "asymmetric spirit" of random graphs.
	
	To determine the tightness of this bound, we implemented a parallel (branch and bound) algorithm and ran it on high-performance-cluster to exhaustively check known asymmetric conference graphs. Our computational results identify asymmetric conference graphs on 37 vertices that attain the bound, proving its tightness and establishing 37 as the smallest possible order for such an extremal graph. We will also discuss related problems and future directions.
	
	This talk is based on joint work with Tatiana Jajcayová.
	
	</details>
- Pastorek, J. (2025). "Forth from Extensions of Partial Automorphisms to the Weisfeiler–Leman Algorithm & Counting Logic & Bijective Pebble Games—and Back Again", [Algebraic Graph Theory Seminar](http://euler.doa.fmph.uniba.sk/Austria-Slovakia.html), 12.12.2025 #graphs #algebra
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	The graph isomorphism (GI) problem sits in an unresolved position between P and NP-complete and is polynomially equivalent to computing an orbit partition of a graph's automorphism group. The Weisfeiler–Leman (WL) algorithm is a central combinatorial method for isomorphism testing that iteratively aggregates local neighbourhood information to approximate this orbit structure. A partial automorphism of a graph is an isomorphism between induced subgraphs of a graph. The set of all partial automorphisms under composition and inverses forms a partial automorphism inverse monoid which encodes complete algebraic information.
	
	In this talk, we discuss how these viewpoints of WL and partial automorphisms can be related. In particular, we review four different but equivalent perspectives on WL and show how they interact. After reviewing the necessary background, we revisit the $k$-dimensional WL algorithm and its logical characterization via bijective pebble games. From duplicator strategies in the bijective k-pebble game played on two copies of the same graph, one can collect all pebbled positions into a set of partial automorphisms of rank at most k. Among others, this set inherits back-and-forth extension properties from the underlying game.
	
	</details>
- Pastorek, J. (2025). "Partial automorphisms and Asymmetric depth of not only sparse graphs." [Košický kombinatorický seminár](https://www.upjs.sk/prirodovedecka-fakulta/pracoviska/ustavy-pf/umat/vv/sem/kokos/), 28.10.2025 #graphs #algebra #complex
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	While it is well-established that almost all graphs are asymmetric, possessing no nontrivial global automorphisms, all graphs contain non-trivial local symmetries which we study using isomorphisms between induced subgraphs, known as partial automorphisms. The set of all partial automorphisms, along with the operations of partial composition and partial inverse of partial maps, forms an inverse monoid, which is a rich and complex algebraic structure. However, it is hard to compute. In this talk, we are motivated by the study of partial automorphism inverse monoids of graphs initiated by [1]. We investigate the extent of these local symmetries through the measure of asymmetric depth of graphs defined through the rank of the largest non-trivial partial automorphism. We established a new, tight lower bound for the asymmetric depth of any simple graph $\Gamma$ on $n$ vertices. Any graph achieving this bound must be a strongly regular graph with parameters $(n, (n−1)/2, (n−5)/4, (n−1)/4)$, also known as a conference graph. We implemented a parallel algorithm for checking asymmetric depth on a high-performance cluster. Using this algorithm, we identified an asymmetric conference graph on 37 vertices that attains this bound, thereby proving its tightness. We also showed that it is one of the smallest possible graphs to attain this bound by checking all asymmetric conference graphs up to 37 vertices. We showed how the bound applies to sparse graphs such as planar graphs.
	
	</details>
- Pastorek, J. (2025). "Maximal Asymmetric Depth and Conference Graphs." Bratislavský seminár z teórie grafov, 23.10.2025 #graphs #algebra #complex
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	Almost all graphs are asymmetric, possessing no nontrivial global automorphisms. Despite this fact, all graphs contain non-trivial local symmetries which we study using isomorphisms between induced subgraphs, known as partial automorphisms. We investigate the extent of asymmetry of graphs through the measure of asymmetric depth defined through the rank of the largest non-trivial partial automorphism. We will show a lower bound for the asymmetric depth of any simple graph $\Gamma$ on $n$ vertices. Any graph achieving this bound must be a strongly regular graph with parameters $(n, (n−1)/2, (n−5)/4, (n−1)/4)$, also known as a conference graph. We implemented a parallel algorithm for checking asymmetric depth on a high-performance cluster. Using this algorithm, we identified an asymmetric conference graph on 37 vertices that attains this bound, thereby proving its tightness. We showed that it is of the smallest possible order to attain this bound by checking all asymmetric conference graphs up to 37 vertices. The talk is based on joint work with Tatiana Jajcayová
	
	</details>

### contributed talks
- Pastorek, J. (2026). "AI4math. Towards automated graph theory? A quest for interesting mathematical questions and conjectures in the age of AI" [Doctoral Colloquia](https://dai.fmph.uniba.sk/w/Doctoral_Colloquia/en) at Comenius University, 19.10.2026 #aimath #ai #graphs [slides](https://janpastorek.com/static/slides/AutoGraphForge%20%E2%80%94%20KAI%20colloquium/index.html#/)
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	OpenAI, Google DeepMind and Anthropic, along with their LLMs have undeniably demonstrated that math problem solving can be done at scale. Yet, the true open frontier remains autonomous discovery, i.e., knowing which questions are worth asking in the first place. Left unconstrained, computational discovery systems do not fail by getting stuck. They fail by drowning researchers in an “avalanche of triviality,” producing potentially millions of technically true but mathematically uninteresting statements.
	
	In this talk, we present results from our recent paper, where I introduce AutoGraphForge, a pipeline designed to autonomously hypothesize, refute, formalize, and verify conjectures in graph theory. The goal of this pipeline has been to find interesting conjectures that cannot be easily proved or disproved by such autonomous computational effort. To separate genuine mathematical interesting statements from combinatorial noise, the system couples counterexample-guided generation with a linear-programming novelty filter to eliminate consequences of a database of known theorems (knowledge base). It then subjects candidates to active counterexample search across hundreds of thousands of (extremal) graphs from our best graph-theoretical databases and by algorithms such as simulated annealing that modify graphs to find such counterexamples. The remaining statements are then exported to the Lean 4 proof assistant to be verified with the help of Lean hammers and LLMs. All partial results such as the effort spent and counterexamples are collected to help us look back and get insight. The hope is to get potentially interesting and somewhat computationally nontrivial statements worth further attention and research. 
	
	Finally, we will discuss what truly makes a mathematical question interesting
	
	</details>
- Pastorek, J. (2026). "AutoGraphForge: Towards Automated Graph Theory Discovery" at [ITAT 2026](https://itat.ics.upjs.sk/index.php?id=program#cadm2)  #ai #aimath #graphs
- Pastorek, J. (2026). "AutoGraphForge: Conjecturing, Refutation and Lean Formalization in One Loop" at [CICM 2026, AI4Math](https://cicm-conference.org/2026/cicm.php?event=ai4math&menu=program) #ai #aimath #graphs 
	<details class="abstract-inline">
	<summary>Peer reviewed abstract</summary>
	 [Abstract AI4MATH @ CICM 2026](https://cicm-conference.org/2026/ai4math/05-pastorek.pdf)
	</details>
- Pastorek, J. (2026). "Extremal asymmetric depth of planar and higher-genus graphs" at [CSGT 2026](https://csgt2026.tuke.sk/) #graphs #algebra #complex
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	Although almost all graphs are known to be asymmetric — having no nontrivial global automorphisms — they may still possess local symmetries in the form of isomorphisms between induced subgraphs, i.e., partial automorphisms. We study such local symmetries via *asymmetric depth*, defined as $d(\Gamma) = n - k_{\max}(\Gamma)$, where $k_{\max}(\Gamma)$ is the maximum rank of a nontrivial partial automorphism of an $n$-vertex graph $\Gamma$. Continuing this line of work on specific graph classes, we prove a tight upper bound $d(\Gamma) \leq 5$ in the class of planar graphs and show that duals of IPR fullerenes can attain this extremal value: any fullerene whose dual achieves $d=5$ must satisfy the *isolated pentagon rule*, the smallest examples occurring on $90$ and $92$ vertices. Exhaustive computations up to $n = 120$ indicate that almost all IPR fullerenes are asymmetric with depth $4$, and those that fail to attain the maximum exhibit hidden, almost-global symmetries broken only locally. We extend the bound to surfaces of higher genus, obtaining $d(\Gamma) \leq 5 + \sqrt{1+48g}$. Paralleling Frucht's gadget technique, we construct an explicit family $\{A_h\}_{h \geq 2}$ by attaching columns of varying lengths of $h$-dimensional hypercubes to a central copy of $Q_h$, and prove $d(A_h) = 2(h-2)$ for $h \geq 3$. Combined with a depth-monotonicity result for induced subgraphs, this realizes every positive integer as an asymmetric depth with increasingly high genus.
	
	</details>
- Pastorek, J. (2026). "Extremely asymmetric graphs and partial automorphisms." In [CSD 11](https://csd11.si/), Kranjska Gora, Slovenia · [Book of Abstracts](https://csd11.si/book-of-abstracts.pdf#page=48), Koper: Slovensko društvo za diskretno in uporabno matematiko, p. 48. [slides](https://csd11.si/slides/01_02_Pastorek.pdf) #graphs #algebra #complex #symmetry #symmetry-breaking
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	Although almost all (fullerene) graphs are asymmetric (having no nontrivial global automorphisms), they may still possess local symmetries in the form of isomorphisms between induced subgraphs, i.e., partial automorphisms. We study such local symmetries via *asymmetric depth*, defined in terms of the maximum rank of a nontrivial partial automorphism.
	
	We prove a tight upper bound on asymmetric depth in the class of (planar) graphs and identify (planar) graphs attaining the extremal value. It turns out that these extremely asymmetric graphs can belong to interesting graph classes.
	
	We demonstrate that any graph achieving general upper bound for asymmetric depth must be a strongly regular graph with parameters $(n, \frac{n-1}{2}, \frac{n-5}{4}, \frac{n-1}{4})$ also known as a *conference graph*. We identified an asymmetric conference graph on 37 vertices that attains these bounds, thereby proving their tightness. It is a graph of the smallest possible order that attains the general bounds.
	
	Furthermore, we restate the general bound in terms of the number of edges, which yields stronger bound for sparse graphs. It turns out that duals of IPR fullerenes of $C_{90}$ on 47 vertices can attain maximum asymmetric depth for planar graphs.
	
	</details>
- Pastorek, J. (2025). "Deeply Asymmetric Structures." [Doctoral Colloquia](https://dai.fmph.uniba.sk/w/Doctoral_Colloquia/en) at Comenius University, 8.12.2025 #graphs #algebra #complex
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	What are symmetries? Symmetries are typically understood globally: an object is symmetric if it has nontrivial automorphisms—transformations preserving the whole structure. It is well-established that almost all graphs are asymmetric, possessing no “global” symmetries. However, global asymmetry does not imply a lack of structure. Every graph exhibits rich “local” symmetries, which we study using isomorphisms between induced subgraphs, known as partial automorphisms. How far can graphs be from having global symmetries? We investigate this question through the measure of asymmetric depth of graphs defined through the order of the domain of the largest non-trivial partial automorphism. We will report on our progress from previous years. Earlier, we established a new, tight upper bound for the asymmetric depth of any graph. We proved that any graph achieving this bound must be a strongly regular graph. We implemented a parallel algorithm on high-performing cluster Clara for checking asymmetric depth on a high-performance cluster. Using this algorithm, we identified an asymmetric conference graph on 37 vertices that attains this bound, thereby proving its tightness. Given that most real-world networks such as brain networks are sparse due to connection costs, we have begun extending this investigation to sparse graphs where we can improve the general upper bound. For planar graphs, we established a tight upper bound by finding duals of asymmetric fullerenes.
	
	</details>
- Pastorek, J., Jajcayová, T. (2025). "Partial automorphism inverse monoids and Maximal Asymmetric Depth of graphs." At the [Fifth Workshop on Constructions of Expanders and Extremal Graphs](http://euler.doa.fmph.uniba.sk/Austria-Slovakia.html), Smolenice · [List of Abstracts](http://euler.doa.fmph.uniba.sk/abstracts-nov-2025.pdf#page=4) #graphs #algebra #complex #symmetry #symmetry-breaking
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	Almost all graphs are asymmetric, possessing no non-trivial global automorphisms, yet all non-trivial graphs contain non-trivial local symmetries and structures which we study using isomorphisms between induced subgraphs, known as partial automorphisms. The set of all partial automorphisms, along with the operations of partial composition and partial inverse of partial maps, forms an inverse monoid, *partial automorphism inverse monoid*. In this talk, we highlight partial automorphism inverse monoids as a natural framework for understanding local symmetry.
	
	We investigate the extent of these local symmetries on graphs through the measure of asymmetric depth of graphs defined through the rank of the largest non-trivial partial automorphism. We established a new, tight lower bound for the asymmetric depth of any simple graph $\Gamma$ on $n$ vertices. Any graph achieving this bound must be a strongly regular graph with parameters $(n, \frac{n-1}{2}, \frac{n-5}{4}, \frac{n-1}{4})$ also known as conference graph. We implemented a parallel algorithm for checking asymmetric depth on a high-performance cluster. Using this algorithm, we identified an asymmetric conference graph on 37 vertices that meets this bound, thereby proving its tightness. We also showed that it is one of the smallest possible graphs to meet this bound by checking all asymmetric conference graphs up to 37 vertices.
	
	This is joint work with Tatiana Jajcayová.
	
	</details>
- Jajcayová, T., Pastorek, J. (2025). "Asymmetric depth of graphs." In [10th Cracow Conference on Graph Theory](https://www.10ccgt.agh.edu.pl/), Kraków: AGH University of Krakow · [Book of Abstracts](https://www.10ccgt.agh.edu.pl/wp-content/uploads/abstract/abstracts_10ccgt_full.pdf#page=19), p. 19. #graphs #algebra #complex #symmetry #symmetry-breaking
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	A partial automorphism of a graph is an isomorphism between its induced subgraphs. The set of all partial automorphisms of a given graph forms an inverse monoid under composition of partial maps and taking partial inverses. In contrast to classical group theory approach to studying symmetries of graphs, where the automorphism group of a graph can be (and almost always is) trivial, the inverse monoid of partial automorphisms of a graph is never trivial. It gives full algebraic description of the graph [1]. In our talk, motivated by the study of partial automorphism inverse monoids of graphs, we investigate symmetries of graphs utilising the measure of asymmetric depth of graphs defined through the rank of the largest nontrivial partial automorphism. We establish a new, tight lower bound for the asymmetric depth of any simple graph $\Gamma$ of order $n$. Any graph achieving this bound must be a strongly regular graph with parameters $(n, \frac{n-1}{2}, \frac{n-5}{4}, \frac{n-1}{4})$ also known as *conference graph*. Via computation performed on a high-performance cluster, we were able to identify an asymmetric conference graph on 37 vertices that meets this bound, thereby proving its tightness. We also show that it is one of the smallest possible graphs to meet this bound.
	
	This is joint work with Ján Pastorek.
	
	</details>
- Pastorek, J. (2025). "Partial automorphisms and Asymmetric depth of graphs." 12th PhD Summer School in Discrete Mathematics, Koper, Slovenia #graphs #algebra #complex
	<details class="abstract-inline">
	<summary>Abstract</summary>
	
	While it is well-established that almost all graphs are asymmetric, possessing no nontrivial global automorphisms, all graphs contain non-trivial local symmetries which we study using isomorphisms between induced subgraphs, known as partial automorphisms. The set of all partial automorphisms, along with the operations of partial composition and partial inverse of partial maps, forms an inverse monoid, which is a rich and complex algebraic structure. However, it is hard to compute. In this talk, we are motivated by the study of partial automorphism inverse monoids of graphs initiated by [1]. We investigate the extent of these local symmetries through the measure of asymmetric depth of graphs defined through the rank of the largest non-trivial partial automorphism. In [2], we established a new, tight lower bound for the asymmetric depth of any simple graph $\Gamma$ on $n$ vertices. Any graph achieving this bound must be a strongly regular graph with parameters $(n , (n−1)/2 , (n−5)/4,(n −1) /4 )$ also known as conference graph. We implemented a parallel algorithm for checking asymmetric depth on a high-performance cluster. Using this algorithm, we identified an asymmetric conference graph on 37 vertices that meets this bound, thereby proving its tightness. We also showed that it is one of the smallest possible graphs to meet this bound by checking all asymmetric conference graphs up to 37 vertices.
	
	</details>
- Pastorek, J. (2025). "Graph isomorphism, asymmetric graphs and partial symmetries", [Doctoral Colloquia](https://dai.fmph.uniba.sk/w/Doctoral_Colloquia/en) at Comenius University in Bratislava #graphs #algebra #complex
- Pastorek, J., Jajcayová, T. (2024). "Asymmetric Graphs and Partial Automorphisms." In Abstracts, CSGT 2024, Ostrava: VŠB–TU Ostrava, pp. 28-29. #graphs #algebra #complex
- Jajcayová, T., Pastorek, J. (2024). "Partial automorphism monoid of graphs and k-Weisfeiler-Leman." In [CSD 10](https://csd10.be/), Leuven: KU Leuven, p. 26. #graphs #algebra
- Pastorek, J., Jajcayová, T. (2024). "Partial automorphism monoid of graphs and Weisfeiler-Leman." In [Študentská vedecká konferencia FMFI UK](https://zona.fmph.uniba.sk/fileadmin/fmfi/studentska_vedecka_konferencia/zbierka2024/svk2024_zbornik.pdf#page=376), Bratislava, p. 366. #graphs #algebra
- Cingel, V., Jajcayová, T., Pastorek, J. (2024). "Partial automorphisms and level of symmetry of asymmetric graphs." In ITAT CADM 2024 #graphs #algebra #complex
- Pastorek, J. (2024). "Search for correspondences between operations on partial automorphisms and k-dimensional Weisfeiler-Leman algorithm." At the [Constructions of Expanders and Extremal Graphs](http://euler.doa.fmph.uniba.sk/Austria-Slovakia.html) workshop. #graphs #algebra
- Pastorek, J. (2023). "Global Versus Local Symmetries." MEi: CogSci Conference. [[Projects/Website/content/publications/symmetries_extended_abstract_2023.pdf|PDF]] #cogsci #complex #graphs #algebra #symmetry
	<details class="abstract-inline">
	<summary>Abstract</summary>

	Symmetry has been a cornerstone of human thought and aesthetics since ancient times in various civilizations. While the ancient interpretation of symmetry encompassed the idea of equal arrangement and proportion, the modern understanding is limited to the set of transformations that leave the object invariant. We investigate the concept of partial (local) symmetry, which may be viewed as a sort of return to the original meaning of the term symmetry, stressing the importance of proportionality but capturing the current meaning of symmetry as well. Moreover, we investigate its significance in various disciplines, such as neuroaesthetics and mathematics. Furthermore, we argue that the concept of local (partial) symmetry, as opposed to global (total) symmetry, is more natural, more general, and better describes natural phenomena and symmetries in abstract structures.

	</details>
- Pastorek, J. (2023). "Semantic Primitives in Word Embeddings." MEi: CogSci Conference. [[Projects/Website/content/publications/semPrimitives.pdf|PDF]] · [[Projects/Website/content/publications/2022 Semester Project - Poster.png|Poster]] #cogsci #ai
	<details class="abstract-inline">
	<summary>Abstract</summary>

	Semantic primitives are the core concepts that possibly all humans share. They cannot be defined by any other concepts, for the chain of definitions ends in them. Finding such a set would provide us with a common communication "mother language". We could use such a set to communicate ethical norms to less developed communities. The list of such primes is already stable, numbering 65 in total including words such as TRUE, GOOD, NOT, YOU, etc. Modern NLP models can capture the semantic similarity of words based on statistical co-occurrences of words. Such models create global embeddings, vectors for each word that occurs in the training where words that co-occur in similar contexts should occupy a similar place in the vector space. The vector spaces produced by these models are based on co-occurrence statistics, and the models do not explicitly encode the fundamental semantic properties associated with semantic primitives. Do the vectors corresponding to semantic primitives emerge near mathematically special regions in the vector spaces of NLP models, despite their lack of explicit encoding in those places? In other words, are the primes close to SVD singular vectors, PCA components, or K-Means cluster centers?

	</details>
- Pastorek, J., Sarto-Jackson, I. (2023). "Unraveling the Hidden Influence of Ernst Mach on the Foundations of Cognitive Science - Interdisciplinary Approach." Kognícia a umelý život 2023 Conference. [[Projects/Website/content/publications/mach.pdf|PDF]] · [[Projects/Website/content/publications/2023 KUZ - Mach.png|Poster]] #cogsci #complex #ai
	<details class="abstract-inline">
	<summary>Abstract</summary>

	Existing narratives often overlook the significant impact of Ernst Mach and the Vienna Circle on the foundations of cognitive science. In this study, we delve into the underexplored influence of Mach's theories on the emergence of cognitive science, employing a unique interdisciplinary approach that blends rigorous argumentation with cutting-edge computational methods in network science and natural language processing. Our findings reveal multiple, previously unrecognized pathways of influence from Mach to pivotal figures in cognitive science, thereby showcasing the efficacy of our combined approach in illuminating the intricate web of intellectual connections. This innovative method offers valuable insights into tracing the potential influences of key thinkers, addressing a longstanding challenge in the history of science arising from the ever-growing corpus of academic literature. To our knowledge, this is one of the first papers to use both citation networks and natural language processing for the investigations of the history of cognitive science.

	</details>
- Pastorek, J., Sarto-Jackson, I. (2023). "Austrian roots of cognitive science through the ideas of Ernst Mach - Interdisciplinary approach." In [Študentská vedecká konferencia FMFI UK](https://zona.fmph.uniba.sk/fileadmin/fmfi/studentska_vedecka_konferencia/zbierka2023/svk2023_zbornik.pdf#page=242), Bratislava, p. 232. #cogsci #complex #ai
	<details class="abstract-inline">
	<summary>Abstract</summary>

	The foundations of cognitive science are often associated with research conducted in the United States and the United Kingdom. However, before the 1940s, Vienna was one of the world's leading intellectual hubs with dominant figures such as Mach, Boltzmann, and Schrödinger, and later became the center of logical positivism regularly hosting Carnap, Schlick, Gödel, Neurath, Tarski, Popper, etc. Therefore, the question arises: how did Austrian philosophers and scientists of the late 19th and early 20th century influence the birth of cognitive science? We explore the influence of Ernst Mach's ideas on the development of cognitive science using a combined argumentative and computational approach. We analyze Mach's work and its connections to founding fathers of cognitive science, and we find evidence of Mach's influence on the foundations of cognitive science through citation networks and natural language processing.

	</details>


### Software
- **AutoGraphForge** — automated conjecturing, refutation and Lean formalization for graph theory ([ITAT 2026 paper](#peer-reviewed-publications)) #aimath #graphs
- **Parallel asymmetric-depth checker** — computes asymmetric depth on the Clara high-performance cluster; used to identify the extremal conference graph on 37 vertices #graphs #algebra #complex
- Further repositories: [github.com/JanPastorek](https://github.com/JanPastorek?tab=repositories)
