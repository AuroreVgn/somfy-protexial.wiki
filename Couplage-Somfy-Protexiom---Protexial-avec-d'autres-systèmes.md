Il est tout à fait possible de coupler l'alarme Somfy via son intégration Home Assistant à d'autres systèmes eux-mêmes dans Home Assistant (Tuya, Netamo, Reolink, ...).

Par contre, il est **impossible de déclencher nativement la sirène**  de l'alarme Somfy sans détection d'une anomalie par l'un de ses détecteurs tout comme il est **impossible de simuler nativement ladite anomalie**.

Une solution matérielle consistant à ajouter un interrupteur sur les fils de détection de l’arrachement de la centrale ou la sirène a été soumise [ici](https://forum.hacf.fr/t/integration-custom-centrale-somfy-protexial/23589/324).

L'**appui long sur le bouton ON d'une télécommande** ou la **saisie du code SOS sur le clavier de l'alarme** permet l'activation de la (des) sirène(s). Malgré une recherche méticuleuse, aucune manière de le faire depuis l'interface web n'a été identifiée.
L'usage d'un switch bot qui presse ledit bouton de la télécommande pourrait être une solution éventuelle.

