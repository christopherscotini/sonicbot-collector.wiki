Welcome to the sonicbot-collector wiki!

# sonicbot-collector

## Estrategias de Leitura:

- Skimming: Estrategia responsavel por ler resumidamento os jogos de uma determinada data. [Resumo de todos os jogos]
	http://localhost:8082/sbcollector/match/list

- Scanning: Leitor que visa localizar as informações que estamos interessados, devemos ser objetivos e seletivos, porque não se faz necessario ler todas as informações. [Detalhe de cada Partida]
	http://localhost:8082/sbcollector/match/{matchId}

- Prediction: É o coração do projeto, é a inteligencia que deduz quais mercados são bons para aposta.
	+ Hipotese Dupla
	+ Gols
	+ Resultado Final
	
	
## ========= ANALISES DE DADOS =========
	
- Resultado Final
	+ 1	- 47,46%
		>= 70 - VERY_LARGE
		>= 60 - LARGE
		>= 40 - MEDIUM
		>= 20 - LOW
	+ 2 - 26,23%
		>= 55 - VERY_LARGE
		>= 45 - LARGE
		>= 25 - MEDIUM
		>= 15 - LOW
- Hipotese Dupla
	+ 1X - 73,77%
		>= 90 - VERY_LARGE
		>= 80 - LARGE
		>= 70 - MEDIUM
		>= 60 - LOW
	+ X2 - 52,54%
		>= 80 - VERY_LARGE
		>= 70 - LARGE
		>= 50 - MEDIUM
		>= 20 - LOW
- Gols
	+ HT - Over 0.5 Scored - 77,33%
		>= 90 - VERY_LARGE
		>= 80 - LARGE
		>= 70 - MEDIUM
		>= 60 - LOW
	+ HT - Over 1.5 Scored - 43,67%
		>= 70 - VERY_LARGE
		>= 60 - LARGE
		>= 40 - MEDIUM
		>= 30 - LOW
	+ AT - Over 0.5 Scored - 65,44%
		>= 90 - VERY_LARGE
		>= 80 - LARGE
		>= 60 - MEDIUM
		>= 50 - LOW
	+ AT - Over 1.5 Scored - 28,11%
		>= 50 - VERY_LARGE
		>= 40 - LARGE
		>= 20 - MEDIUM
		>= 10 - LOW
		