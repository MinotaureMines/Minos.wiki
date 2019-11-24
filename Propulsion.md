# Propulsion

L'idée est d'avoir une propulsion compact, puissante et rapide. Utiliser un moteur brushless avec un codeur incrémental et un réducteur semble pouvoir satisfaire ces contraintes(quelque chose similaire à [ça](https://www.youtube.com/watch?v=VsecsMZuupI)). [ODrive](https://odriverobotics.com/) a développé une carte pour contrôler les moteurs brushless pour les utiliser en robotique. C'est un projet opensource et ils donnent beaucoup d'informations utiles (comme des exemples de moteurs et de codeurs utilisés ou le système de contrôle des moteurs).

## Cahier des charges
### Taille
Le robot doit faire moins de 20 cm de largeur. Donc, le bloc moteur doit faire moins de 10 cm avec les roues.
### Vitesse
Pour avoir un ordre de grandeur, disons que nous voulons un robot qui puisse suivre un homme marchant rapidement donc environ 1m/s.
Supposons que les roues feront environ 5 cm.
Le robot aura donc une vitesse de 0,005236 x RPM (m/s). Pour atteindre les 1 m/s, l'arbre de la roue devra tourner à 200 tours/min.