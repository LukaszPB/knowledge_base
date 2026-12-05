
==🔴CONS:==
- ==🔴duży zakres, każdy z trzech etapów będzie wymagający i bardzo czasochłonny może nie starczyć czterech lat==
- ==🔴brak uwzględnienia big data==
- ==🔴predykcja oparta na programowaniu probabilistycznym może zauważalnie obniżać dokładność==
==🟢PROS:==
- ==🟢kompleksowe rozwiązanie==
- ==🟢rozwiązanie interpretowalne i przyczynowe (ciężej o lepszą wyjaśnialność)==
- ==🟢związane z moją pracą zawodową==
- ==🟢mniej oblegana nisza niż podejścia oparte na wyjaśnianiu modeli black-box==
- ==🟢potencjał na trzy artykuły zwieńczone łączącym je doktoratem==

Goal is to create an equation describing all factors impacting survivability of the target, that equation can be later easily understood and explain the impact of each one of them. 
Thanks to this equation we can later train a model that predicts baseline survivability clear off any superficial inferences.
Having this to parts we can easily perform what-if analysis showing how changes in each factor impact our hazard function
Lastly we can add MIP optimiser to find optimal actions to perform, so the survivability will be the highest

trzy etapy:
1. dostosowanie jednej z metod tworzenia grafów przyczynowości do problemu analizy przeżycia
   ![[Pasted image 20261205115830.png]]
   Lub znalezienie istniejącej metody
   ![[Pasted image 20261205120322.png]]
   szczególnie ciekawy jest CausalCoxMGM z 2026 roku
2. Zastosowanie programowania probabilistycznego do zmierzenie siły efektów przyczynowości wyznaczonych dzięki metodzie z punktu 1.
3. Podzielenie współczynników wyznaczonych w punkcie 2 na zmienne niezależne od nas (np. rozmiar guza) i parametry (czyli decyzje np. dawka leku). Następnie wykorzystanie optymalizatora do znalezienia najlepszej strategii leczenia dla danego pacjenta poprzez optymalizacje współczynników 

Jak można uwzględnić big data:
- Jeśli chodzi o graf przyczynowości to jeszcze nie wiem
- w pracy oddzielnie trenujemy model bayesowski dla każdej kategorii produktów (słodycze, napoje, alkohol), dzięki czemu można zrównoleglić obliczenia
- programowanie probabilistyczne długo wyznacza współczynniki ale niemal natychmiastowo wylicza wartości dla konkretnych wierszy, bo to tylko rozwiązanie kilku równań
- SVI (Stochastic Variational Inference) metoda przybliżania rozkładów współczynników oparta na minimalizowaniu ELBO (Evidence Lower Bound). Dzięki temu że to aproksymacja, stosunkowo dobrze skaluje się z big data
- W pracy używamy MIP do optymalizacji właśnie takich współczynników dla big data więc powinno być to możliwe, zwłaszcza jak jesteśmy w stanie ograniczyć przestrzeń poszukiwań za pomocą twardych reguł opisujących rzeczywistość 