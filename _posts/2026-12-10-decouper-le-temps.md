---
published: false   # passe à true quand le billet est prêt
title: Découper le temps n'est pas neutre
lead: Quand on passe du jour à la semaine, l'hypothèse d'échangeabilité peut tomber sans bruit.
tags: [inférence causale, émulation d'essai cible]
math: true
---

<!-- ✏️ Billet d'exemple : il montre les équations, le code et l'encadré. Réécris-le avec tes propres mots et chiffres. -->

Dans une émulation d'essai cible, on découpe souvent le suivi en intervalles : un jour, une semaine, un mois. C'est pratique. Mais ce choix n'est pas qu'un détail d'implémentation.

Si le traitement peut être initié **pendant** un intervalle, on fait comme s'il l'avait été au début. Les patients sont alors classés « traités » à un moment où ils ne l'étaient pas encore, et ce qui s'est passé entre-temps s'invite dans la comparaison.

Formellement, on veut estimer

$$
\text{ATE}(t) = \Pr\big(Y^{a=1}(t) = 1\big) - \Pr\big(Y^{a=0}(t) = 1\big),
$$

sous l'hypothèse d'échangeabilité conditionnelle à chaque temps $$k$$ :
$$Y^{\bar a} \perp\!\!\!\perp A_k \mid \bar L_k, \bar A_{k-1}$$. Plus l'intervalle est large, plus $$\bar L_k$$ mesuré au début de l'intervalle s'éloigne de l'état réel du patient au moment de la décision.

```r
# Même cohorte, deux grains temporels
library(dplyr)

agreger <- function(data, largeur) {
  data |>
    mutate(intervalle = floor(jour / largeur)) |>
    group_by(id, intervalle) |>
    summarise(traite = max(traitement), evenement = max(deces), .groups = "drop")
}

par_jour     <- agreger(cohorte, largeur = 1)
par_semaine  <- agreger(cohorte, largeur = 7)
```

<div class="takeaway" markdown="1">
La largeur des intervalles fait partie du protocole : choisis-la, justifie-la et teste sa sensibilité.
</div>
