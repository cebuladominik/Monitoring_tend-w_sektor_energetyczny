AI Trend Agent - Offshore Energy Analysis (Case Study: Kierunek ORLEN)

Projekt inteligentnego agenta analitycznego opartego na Dużych Modelach Językowych (LLM), stworzony w ramach procesu rekrutacyjnego do programu stażowego Kierunek ORLEN. System automatyzuje proces monitorowania trendów w sektorze energetycznym, ze szczególnym uwzględnieniem morskiej energetyki wiatrowej (Offshore Wind).

Cel Projektu

Głównym zadaniem agenta jest agregacja nieustrukturyzowanych danych z branżowych kanałów RSS, ich synteza oraz ekstrakcja kluczowych wskaźników biznesowych do ustrukturyzowanego formatu JSON.


Architektura Rozwiązania

System został zaprojektowany w profesjonalnym środowisku JetBrains DataSpell. Wykorzystuje nowoczesny stos technologiczny zapewniający stabilność i precyzję wyników:

    Język: Python 3.10+ 

    Model AI: gpt-4o-2024-08-06

    Ekstrakcja danych: feedparser

    Walidacja i struktura: Pydantic 

    Bezpieczeństwo: python-dotenv (zabezpieczenie klucza API) 

Kluczowe Funkcjonalności

    Grounding: Eliminacja halucynacji – model wnioskuje wyłącznie na podstawie dostarczonych tekstów źródłowych.

    Analiza Sentymentu: Klasyfikacja wydźwięku informacji (Pozytywny/Negatywny/Neutralny) w oparciu o kryteria rynkowe (np. finansowanie, regulacje, bariery technologiczne).

    Synteza Makrotrendów: Generowanie zwięzłych podsumowań łączących wiele wątków informacyjnych w jeden trend biznesowy.

    Structured JSON Output: Matematyczna pewność formatu wyjściowego dzięki integracji Pydantic z punktem końcowym .parse() od OpenAI.