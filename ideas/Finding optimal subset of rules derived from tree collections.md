
trees don't need to be simple, you can use oblique decision trees

Dobrze współgra to ze środowiskami federacyjnymi gdzie mamy kilka zbiorów danych których nie możemy połączyć. Metoda wygląda następująco:
1. Każdy na swoim zbiorze danych trenuje wybrany czarnoskrzynkowy model oparty na kolekcjach drzewiastych np. LGBM który dobrze skaluje się z big data
2. Na podstawie każdego drzewa z tych modeli, wyznaczamy zestaw reguł (należy zapewne uwzględnić kolektywny charakter kolekcji drzewiastych które np. głosują nad decyzją lub sumują poprawki. Było by to jedno z istotnych wyzwań, chyba że zostało już opisane w literaturze)
3. Bierzemy zestaw wszystkich reguł i następnie optymalizujemy je tak, aby minimalny ich podzbiór zachował maksimum dokładności predykcyjnej