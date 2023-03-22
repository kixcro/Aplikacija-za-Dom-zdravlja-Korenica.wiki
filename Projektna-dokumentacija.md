Ovdje se nalazi projektna dokumentacija. Ona obuhvaća podatke vezane uz razvoj aplikacije i tok projekta. Projektna dokumentacija opisivat će se kako razvoj teče i sadržavat će skice, nacrte i slike predložene od strane projektanta i ravnateljice doma.

# 1. Glavne funkcionalnosti aplikacije
U tablici ispod bit će navedene glavne funkcionalnosti aplikacije i njihova objašnjenja.
| Oznaka | Funkcionalnost | Objašnjenje |
| --- | --- | --- |
| F01 | Unos novog putnog naloga | Najvažnija funkcionalnost aplikacije omogućuje korisnicima unos novog putnog naloga u bazu podataka. Putni nalog se sastoji od sljedećih podataka: ime i prezime pacijenta, datum i vrijeme pretrage, odredište (_bolnica u koju se pacijent vozi sanitetskim vozilom_), polazište (_adresa na kojoj će sanitetsko vozilo preuzeti pacijenta_), šifra (_registracijska oznaka_) sanitetskog vozila i napomena (_koju doktor ostavlja kolegama u slučaju potreba za promjenama_). Prilikom unosa punog naloga, u slučaju preopterećenosti odabranog sanitetskog vozila, pojavljuje se poruka da je odabrano sanitetsko vozilo preopterećeno.
| F02 | Prikaz kalendara | Funkcionalnost prikaz kalendara omogućuje korisnicima pregled kalendara. Klikom na određeni dan u kalendaru iz baze podataka prikupljaju se podaci vezani uz naloge u određenim danima. Uređivanje kalendara nije moguće, on služi samo za brzi pregled naloga u odabranom danu.
| F03 | Prikaz slobodnih i zauzetih sanitetskih vozila | Funkcionalnost za prikaz slobodnih i zauzetih sanitetskih vozila omogućuje korisnicima pregled sanitetskih vozila koja Dom zdravlja ima na raspolaganju. Vozila su šifrirana prema registracijskoj oznaci vozila. Administratoru je moguće dodavati i micati vozila iz popisa vozila. Klikom na određeno vozilo, mogu se vidjeti nalozi vezani uz odabrano vozilo na trenutni dan. 
| F04 | Pregled unesenih putnih naloga |
## 1.1. F01 - Unos novog putnog naloga
Funkcionalnost _Unos novog putnog naloga_ je najvažnija funkcionalnost aplikacije i središnji dio programa. 
Unos novog putnog naloga omogućuje korisnicima (u nastavku doktori) unos putnog naloga za jednog pacijenta. Sa glavne forme, pritiskom na gumb _Novi nalog_, otvara se forma za unošenje putnog naloga. Prva skica forme napravljena u alatu Figma, prikazana je na slici ispod.
![](https://raw.githubusercontent.com/kixcro/Aplikacija-za-Dom-zdravlja-Korenica/main/Dokumentacija/Novi%20nalog%20form_ver1.png)