![](https://4.bp.blogspot.com/-jgm-hbooeps/YCkr8Wrvl5I/AAAAAAAAACw/nLTpAmjNrE0ooJi-Urycvko6IeyXk2RuwCK4BGAYYCw/w1440/Intestazione.png)

**Synergy-Chess was born from the idea** of limiting the errors that can derive from the positional analysis of a single chess engine and, in this regard, the aforementioned program brings together a group of 8 NNUE chess engines each with an ELO value of over 3400 (June 2022).

Synergy-Chess is free, open source, works in Windows environment, requires the presence of the free Python program + python-chess library and must be installed on the free Arena 3.5.1 chess GUI because it has been extensively tested on this.

Before describing the Synergy-Chess logistic system, 
let's revisit the opinions of detractors who contest this chess system of collective analysis and consider an alternative theory :

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh9MwFrpriw6Y61N75xfCaHhMMYGGU-Q7GVXwzNlTjtZDI4RvhGN7SQVYxtM6Rn98pXuhVFRPWnxePKvATPJx0BTb7ueSfiCJPhNrmhtzT0aBwTsNRadNhz_oe_8mww8alpfgKokCdxakgWNHvi9Rb_ClouyuDP4j5RHWyA9jYxdjFl6d8YHxkfjqLfig/s1280/CPU.jpg)

**detractors of collegiate analytic systems** such as Synergy-Chess rightly argue that a single chess engine will always have greater depth of analysis because it uses all available CPU power, while collective analysis systems must necessarily divide CPU processing power among multiple chess engines involved in the analysis, and the graph published above highlights the accuracy of their statements, however there are some intermediate details that alter this logistics, and now we let's go to explore them ;

![](https://miro.medium.com/max/1280/1*--Yt48aQRrny01UObZRqQQ.jpeg)

**So, summing up,**
we have 1 single opponent chess engine with over 3400 ELO points which in 5 seconds analyzes a position with a depth of, suppose, 80, and then we have 8 opponent chess engines each with over 3400 ELO points which, again in 5 seconds, analyze a position with a depth of 10

**Now let's imagine organizing a tournament** in which Synergy-Chess plays against a single chess engine with an ELO score greater than 3400 and that the 2 competitors are assigned a time of 15, 20 or 30 minutes per game.

The tournament takes place on a single and modern PC that houses the 2 chess engines and the CPU used is an Intel i7 with 6 Cores 64 GB of Ram

Each chess engine has its own custom parameters, but the opening book, hash memory, the ending tablesas, CPU core usage, and Ponder parameter are the same for both competitor chess engines.

![](https://miro.medium.com/max/1400/1*GgC-38bWatoAWDpvfrT_Iw.jpeg)

a) every chess machine devotes more or less time to analysis
based on the complexity of the position and the playing time available, then in simple or forced situations the chess engine analyzes with minimum depth and time and in this way saves precious seconds that can be spent in more complicated positions, therefore in these game phases the greater depth of analysis of the single chess engine is irrelevant.

b) in electronic chess it is impossible to analyze all the combinations, it would take too long, but with modern CPUs it is now possible to obtain in-depth analyzes in a few seconds or at most in a few minutes in extremely complex positions.

c) therefore, by virtue of the seconds saved and accumulated in the simplest situations in which analytical depth is not necessary and thanks to the processing speed of modern CPUs, it is now possible to constantly reach and exceed the Minimum Threshold relating to the depth of analysis it generates a high-level quality of responses and in a short time.

d) Therefore, even if the single chess engine can have a greater depth of analysis, in a game of 15, 20 or 30 minutes this advantage is not decisive for the outcome of the duel for the theoretical reasons described above.

Obviously all of this is not officially certified by the chess authorities, however the Synergy-Chess program is available for free on Github for anyone wishing to test the aforementioned theory and its performance - https://github.com/scacchig/Synergy-Chess


![](https://miro.medium.com/max/1280/1*BmIHlhaumM5jtVwtfSUSKQ.jpeg)


**Riassunto delle funzioni logistiche di Synergy-Chess**

per scegliere una singola mossa da inviare alla GUI di scacchi il programma impone una serie di condizioni posizionate in ordine cronologico, cosicchè quando incontra una condizione che corrisponde il sistema sceglie quella mossa e le condizioni successive vengono ignorate.

**Il prioritario sistema di verifica** si basa sulla maggioranza assoluta di mosse uguali fra i primi 7 chess engines, poi eventualmente subentra la verifica di maggioranza assoluta secondaria che prevede anche il risultato del chess engine numero 8

**Se i  2 livelli di maggioranza** falliscono esiste quasi sicuramente una situazione di parità, quindi il programma esplora tutte le combinazioni generate dai primi 7 chess engines che possono formare una situazione di parità dando la precedenza ai gruppi formati da 3 chess engines, e se trova una corrispondenza il programma applica la differenza di punteggio posizionale fra i gruppi in parità premiando ovviamente la mossa con il punteggio più alto.

**Finally**, if the first 7 chess engines all give different answers,
in this case the move of the number 8 chess engine is rewarded,
which in any case has a respectable ELO score, over 3400 ;
this situation is possible, but it is very unlikely to occur

**Conclusion**
my tests give excellent results,
but I invite the readers of this article and all chess enthusiasts to try the free and open source program Synergy-Chess, also, if any chess GUI author wanted to test the system and then implement it in their GUI it would be great because this simplifies the use of the system and makes it accessible even to inexperienced computer users.

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEicE4RRvkmvqteklm808JqxHmY7Fy0mE_7GSB-bp72syp_LqdKzg9SuhqM8tYcEftaH8czko0cZBpd2CKqWfI8NX0bxl_P0Rp1HO14eQRU72mkur-lFlK0dRVmrCu7gB0zHyAhBirGDy8UHOXhlvlpDTYDYTcsco5ZvMGV6uThgr1QMW3lPs0hbwJ3KIA/s945/Article.jpg)



