# Text to Math Problem Solver (Groq + LangChain + Streamlit)

## Description

Cette application est un chatbot mathématique développé avec Streamlit, LangChain et l’API Groq.
Elle permet de résoudre des problèmes mathématiques en langage naturel, d’expliquer les étapes du raisonnement et, si nécessaire, d’utiliser des outils externes comme Wikipedia pour enrichir les réponses.

Le modèle recommandé est qwen/qwen3-32b, utilisé comme moteur principal de raisonnement.

## Objectif du projet

Résoudre des problèmes mathématiques en langage naturel

Fournir des explications détaillées étape par étape

Utiliser un agent capable d’appeler des outils externes

Offrir une interface simple via Streamlit

## Architecture

L’application repose sur une architecture Agent + Tools.

## LLM principal

Le modèle (ex: qwen/qwen3-32b) agit comme cerveau central :

comprend la question

décide s’il doit utiliser un outil

génère la réponse finale

## Tools

Les tools sont des fonctions externes que l’agent peut appeler si nécessaire :

Recherche Wikipedia

Autres outils possibles (API, base de données, etc.)

Important :
Le raisonnement n’est pas un tool.
Le modèle principal gère déjà le raisonnement.

## Stack technique

Streamlit : interface utilisateur

LangChain : gestion de l’agent et des tools

Groq API : exécution rapide du modèle LLM

Qwen3-32B : modèle de raisonnement