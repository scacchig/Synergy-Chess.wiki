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



