- **Phase:** Find data
- **Date:** 9 Dec 2026
- **Tool/Model:** Gemini (Hydrogen)

---

# Question:
dove posso trovare dati aperti sui flussi turistici invernali e sugli impianti di sci in provincia di sondrio?

# Answer:
La fonte principale e più pulita per entrambi gli ambiti è il portale Open Data di Regione Lombardia (dati.lombardia.it), che offre dataset scaricabili direttamente in CSV/JSON o interrogabili via API Socrata, tutti filtrabili per provincia (SONDRIO) o per codice ISTAT comunale.

1. Flussi turistici invernali (arrivi e presenze)   
I dataset sono gestiti da PoliS-Lombardia su fonte ISTAT e aggiornati al 22 ottobre 2026, coprendo la serie storica 2019–2025:   

Flussi turistici mensili nei comuni lombardi (mzxz-sz25): è il più utile per isolare la stagione invernale (es. novembre–aprile) a livello comunale. Riporta arrivi e presenze mensili. Nota metodologica importante: i comuni con meno di 4 strutture ricettive sono oscurati con "Dato riservato" per motivi di privacy statistica.

Flussi turistici nei comuni lombardi (vyxt-7jdx): aggregato annuale per comune, suddiviso tra turisti italiani/stranieri e strutture alberghiere ed extra-alberghiere.   

Flussi turistici per mese nelle province lombarde (xzck-giqt): utile se ti serve un benchmark provinciale o la provenienza geografica (regione per gli italiani, stato per gli stranieri) incrociata con il mese di soggiorno.   

Se invece ti servono report sintetici o dati freschissimi sul 2026 (incluso l'impatto di Milano Cortina 2026, non ancora presente nei CSV Open Data 2019–2025), puoi consultare i comunicati e i PDF della Camera di Commercio di Sondrio e di APF Valtellina, basati sulla piattaforma provinciale ABIT. Esiste inoltre la dashboard interattiva dell'Osservatorio Regionale del Turismo per controlli rapidi.

2. Impianti di sci e piste
Sempre su dati.lombardia.it trovi i dati tecnici e geografici ufficiali:   

Impianti di risalita (in7n-eamt): il dataset completo con 48 colonne. Include comune, codice_istat, comprensorio, stazione_sciistica, tipo_impianto, portata_oraria e le coordinate geografiche del varco di partenza. Perfetto per fare un join diretto con i flussi turistici tramite codice_istat o nome del comune.   

Mappa Piste da sci (4dgt-3wqv): elenco delle piste lombarde (con località e provincia), utile se vuoi incrociare il numero o la tipologia di tracciati con gli impianti.   


API E015 (Sport): ecosistema di Regione Lombardia che espone servizi API di geolocalizzazione per impianti di risalita, piste e scuole di sci.   


Attenzioni pratiche per l'analisi
Quando unisci mzxz-sz25 e in7n-eamt, tieni presente che la granularità dei due dataset è diversa: alcuni comprensori sciistici si estendono su più comuni (dove alcuni piccoli comuni potrebbero avere il dato turistico oscurato), mentre i flussi turistici misurano solo chi pernotta sul territorio e non i pendolari giornalieri che usano gli impianti.   
