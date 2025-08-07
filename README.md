# 🛡️ Batalha RPG em Python
Este projeto é uma simulação simples de um sistema de batalha em turnos inspirado em RPGs, implementado em Python com base na Programação Orientada a Objetos (POO).
O jogador controla um herói pré-definido e enfrenta um inimigo também pré-definido, podendo escolher entre ataques normais ou especiais.

## Funcionalidades
- Personagens pré-definidos com atributos personalizados

- Sistema de ataque com dano baseado no nível do personagem.

- Ataques especiais com dano ampliado.

- Batalha em turnos com interação via terminal.

- Encapsulamento e herança aplicados na estrutura do código.

##  Estrutura das Classes
- Personagem: Classe mãe com atributos e métodos básicos (nome, vida, nível, atacar, receber ataque).

- Heroi: Herda de Personagem e adiciona o atributo habilidade, além de um ataque especial.

- Inimigo: Também herda de Personagem e adiciona o atributo tipo.

- Jogo: Classe orquestradora responsável por iniciar a batalha e controlar os turnos.

## 🕹️ Como Jogar
1. Clone este repositório:
``` bash
git clone https://github.com/isabelarosaf/batalha-rpg-poo.git
cd batalha-rpg-poo
``` 
2. Execute o jogo:
``` bash
python jogo.py
```
## Requisitos
- Python 3.6 ou superior

- Biblioteca padrão (random)

## 🧠 Aprendizados
Este projeto foi criado como forma de praticar conceitos fundamentais da Programação Orientada a Objetos em Python, como:

- Encapsulamento

- Herança

- Sobrescrita de métodos

- Composição de classes

# ENGLISH VERSION

# RPG Battle in Python
This project is a simple turn-based battle simulation inspired by RPG games, implemented in Python using Object-Oriented Programming (OOP).
The player controls a predefined hero and faces a predefined enemy, with the option to choose between normal and special attacks during each turn.

## Features
- Predefined characters with custom attributess

- Attack system with damage based on character level

- Special attacks with increased damage

- Turn-based battle with terminal interaction

- Use of encapsulation and inheritance in code structure

## Class Structure
- Personagem (Character): Base class with basic attributes and methods (name, health, level, attack, receive damage)

- Heroi (Hero): Inherits from Personagem and adds a skill attribute, plus a special attack

- Inimigo (Enemy): Also inherits from Personagem and adds a type attribute

- Jogo (Game): Orchestrator class responsible for starting the battle and managing turns

## How to Play
1. Clone this repository:

```bash
git clone https://github.com/isabelarosaf/batalha-rpg-poo.git
cd batalha-rpg-poo
```
2. Run the game:

```bash
python jogo.py
```
## Requirements
- Python 3.6 or higher

- Standard library only (random)

## 🧠 What I Learned
This project was created as a way to practice core Object-Oriented Programming concepts in Python, such as:

- Encapsulation

- Inheritance

- Method overriding

- Class composition

