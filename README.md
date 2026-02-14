# Autonomiczny System Monitoringu i Naprawy Klastra NoSQL

## Opis projektu
Projekt realizuje zaawansowany system monitorowania zasobów sprzętowych oraz nadzoru nad dostępnością klastra bazy danych Apache Cassandra. System został zaprojektowany zgodnie z paradygmatem Self-Healing Infrastructure oraz Infrastructure as Code (IaC).

Projekt łączy wymagania dwóch przedmiotów:
1. Bazy Danych: Wykorzystanie klastra 3-węzłowego, replikacji danych oraz analityki szeregów czasowych (Time-Series) przy użyciu funkcji agregujących CQL.
2. Automatyzacja Procesów: Implementacja zamkniętej pętli sterowania z wykorzystaniem Ansible do automatycznej naprawy infrastruktury oraz generowania raportów poincydentalnych.

## Architektura Systemu
* Baza danych: Klaster Apache Cassandra (3 węzły w kontenerach Docker).
* Agent Monitorujący: Skrypt Python wykorzystujący bibliotekę psutil do odczytu zasobów oraz cassandra-driver do komunikacji z klastrem.
* Silnik Automatyzacji: Ansible wywoływany przez agenta w celu przywrócenia sprawności systemu lub wykonania zadań analitycznych.

## Funkcjonalności
* Monitoring Zasobów: Zbieranie danych o zużyciu CPU i RAM oraz zapis do bazy danych co 2 sekundy.
* Self-Healing: Automatyczne wykrywanie awarii dowolnego węzła (node1, node2, node3) i jego restart przez Ansible.
* System Alertowy: Detekcja przeciążenia procesora (Threshold > 80%) i powiadamianie systemowe.
* Raportowanie Post-Mortem: Automatyczna ekstrakcja danych z Cassandry po ustąpieniu przeciążenia (obliczanie AVG/MAX CPU) i zapis do raportu technicznego.

## Instrukcja uruchomienia

### 1. Uruchomienie infrastruktury (Docker)
W głównym folderze projektu wykonaj:
docker-compose up -d

Odczekaj około 60 sekund na pełną inicjalizację węzłów. Stan klastra możesz sprawdzić komendą:
docker exec cassandra-node1 nodetool status

### 2. Przygotowanie środowiska Python
Zalecane jest użycie wirtualnego środowiska:
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

### 3. Uruchomienie agenta
python3 monitor_agent.py

## Scenariusze demonstracyjne
1. Test Naprawy (Self-Healing): W osobnym terminalu wpisz docker stop cassandra-node2. System wykryje zmianę statusu w nodetool i uruchomi Playbook Ansible, który podniesie kontener.
2. Test Przeciążenia (Reporting): Uruchom obciążenie procesora (np. stress --cpu $(nproc) --timeout 20). Po powrocie zużycia CPU poniżej 80%, system automatycznie wygeneruje plik incident_analysis_*.txt z wynikami analitycznymi prosto z bazy danych.
