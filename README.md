# Examen Flask Docker - Fatima Ezzahra Ben Khay

## Description
Cette application web a été développée avec Python Flask.
Elle affiche le nom et prénom de l'étudiante sur une page web accessible via une route spécifique.

## URL de l'application
http://localhost:5000/exercice

---

## Structure du projet

- mod_main.py : fichier principal contenant l’application Flask
- requirements.txt : fichier contenant les dépendances (Flask)
- Dockerfile : fichier pour créer l’image Docker
- README.md : documentation du projet

---

## Exécution en local

1. Installer les dépendances :
   pip install -r requirements.txt

2. Lancer l’application :
   python mod_main.py

3. Accéder à l’application :
   http://127.0.0.1:5000/exercice

---

## Exécution avec Docker

1. Construire l’image Docker :
   docker build -t examen_faza .

2. Lancer le conteneur :
   docker run -p 5600:5000 examen_faza

3. Accéder à l’application :
   http://localhost:5600/exercice

---

## Résultat attendu

La page affiche :

Fatima Ezzahra Ben Khay

---

## Remarque

L'application est exécutée dans un conteneur Docker et accessible via le port 5000.