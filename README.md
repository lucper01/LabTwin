# LabTwin

Simulateur de passations synchronisées sur l’inspiration, inspiré de SOFT. Ouvrir index.html dans un navigateur. Aucun serveur requis.

- **Chronogramme** présente le front inspiratoire, la commande TTL de 10 ms et le stimulus. Les durées de 500, 1 000 et 1 500 ms peuvent alterner ou rester fixes.
- **Passations** simule 100 séries en incrémentant la graine. L’histogramme représente la durée totale. Les centiles 5 et 95 utilisent les rangs 5 et 95 sur 100.
- **Comparaison** conserve une configuration A et mesure les écarts avec les réglages actuels B. Les réglages, la référence A et le thème sont enregistrés localement lorsque le navigateur le permet.
- **Journal** détaille les horodatages. Les deux exports CSV incluent les paramètres de simulation.

Les cycles respiratoires varient uniformément autour de la période nominale. L’inspiration représente 40 % du cycle. Le délai fixe entre essais regroupe réponse et intervalle inter-essais. Les pauses de bloc s’y ajoutent. La dernière stimulation termine la passation. Le dépassement mesure la partie du stimulus qui suit la fin de l’inspiration déclenchante.

Les profils servent d’exemples. Aucun signal physiologique réel ni aucune latence matérielle ne sont mesurés. La simulation ne reproduit pas toutes les étapes du script SOFT.
