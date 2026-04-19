**Treść zadania.**
Zadanie polega na stworzeniu klasyfikatora obrazków przypisującego zadanym wejściom jedną z 50 klas, takich jak przedmioty czy zwierzęta. Do dyspozycji mają Państwo:
- `train.zip` - archiwum ze zbiorem treningowym, w którym obrazom przyporządkowane zostały ich klasy na podstawie podfolderów, w których się one znajdują. Zbiór treningowy przygotowany jest tak, żeby można było go łatwo załadować za pomocą klasy `ImageFolder`, przykładowo jako:
```
import torchvision

trainset = torchvision.datasets.ImageFolder("train/")

map_class_to_idx = dataset_clean.class_to_idx  # map nazwy klasy na index
```
- `test.zip` - zbiór testowy z obrazami, bez przypisanych klas. 

Skuteczność stworzonego przez Państwa modelu będę sprawdzał w oparciu o **średnie accuracy na wszystkich klasach**, którego kod zamieściłem w pliku `helpers.py`. 