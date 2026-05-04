# predictive-maintenance-cnn-lstm
Ce projet utilise des modèles stochastiques et le Deep Learning pour prédire les pannes de disques durs en utilisant les données de capteurs S.M.A.R.T.

📝 Présentation
L'objectif est d'anticiper les défaillances matérielles dans les centres de données en analysant l'évolution temporelle des capteurs sur des fenêtres de 5 jours.

🚀 Architecture du Modèle
Nous avons implémenté une architecture hybride :

CNN (Convolutional Neural Network) : Pour l'extraction des caractéristiques spatiales des capteurs.

LSTM (Long Short-Term Memory) : Pour capturer la dépendance temporelle et la dégradation du matériel.

📊 Résultats
Dataset : Backblaze Hard Drive Stats.

Performance : Bonne détection des pannes malgré un fort déséquilibre des classes.

Outils : Python, Pandas, TensorFlow/Keras, Scikit-learn.

Données : Les données utilisées proviennent du dataset public de Backblaze (Hard Drive Stats). Vous pouvez les télécharger ici : https://www.backblaze.com/cloud-storage/resources/hard-drive-test-data
