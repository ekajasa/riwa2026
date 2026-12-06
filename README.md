#1. Kreiranje i kloniranje repozitorija
Na GitHubu odaberi New repository, upiši naziv iz zadatka i klikni Create repository. Kopiraj HTTPS adresu. U VS Codeu otvori Git Bash terminal u mapi u koju želiš preuzeti projekt.
git clone https://github.com/KORISNIK/RIWA-ishod_12.git
cd RIWA-ishod_12
code .
U drugom primjeru naziv je RIWA-ishod2. Zamijeni KORISNIK svojim GitHub korisničkim imenom. code . otvara trenutnu mapu u VS Codeu (ako je naredba dostupna).
"2. Kreiranje README.md
touch README.md
Otvori datoteku u VS Codeu i upiši naslov, svoje ime i prezime te datum. U prvom primjeru zapisuj i korištene naredbe. U oba primjera kasnije dodaj poveznicu stranice, API podatke i odgovor.
#3. Kreiranje mapa
mkdir frontend backend
ls
README.md mora ostati u korijenu repozitorija, zajedno s mapama frontend i backend.
#4. Kreiranje Quasar projekta
cd frontend
npm init quasar
Odaberi App with Quasar CLI, naziv quasar-project, JavaScript i ostale postavke prema uputi profesorice. Ako CLI nije instaliran: npm install -g @quasar/cli.
cd quasar-project
npm install
quasar dev
Ako je instalacija paketa već obavljena tijekom kreiranja, npm install nije potrebno ponavljati. Ostavi terminal pokrenut dok testiraš stranicu.

  #Prvi primjer | UnosPage.vue
4. i 5. Stranica, unos i funkcija
U drugom Git Bash terminalu, iz mape frontend/quasar-project, kreiraj stranicu:
quasar new page UnosPage
Otvori src/pages/UnosPage.vue i zamijeni sadržaj sljedećim kodom. Ovaj primjer ispisuje rezultat u konzolu i QCard.
<template>
  <q-page padding>
    <h4>Unos podataka</h4>
    <q-input v-model="ime" label="Ime" />
    <q-input v-model="prezime" label="Prezime" />
    <q-btn label="Spremi" color="primary" @click="spremi" />
    <q-card class="q-mt-md" v-if="rezultat">
      <q-card-section>{{ rezultat }}</q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
const ime = ref('')
const prezime = ref('')
const rezultat = ref('')

function spremi () {
  rezultat.value = ime.value + ' ' + prezime.value
  console.log(rezultat.value)
}
</script>
v-model povezuje unos s varijablom; ref omogućuje reaktivnost; .value koristimo u JavaScriptu; @click poziva funkciju; v-if prikazuje karticu tek kada postoji rezultat. Konzolu otvori tipkom F12 → Console.
Ruta do stranice
{ path: 'unos', component: () => import('pages/UnosPage.vue') }
Dodaj objekt unutar children liste u src/router/routes.js (odvoji zarezom od drugih ruta). Otvori adresu koju ispiše quasar dev, npr. http://localhost:9000/#/unos. Ako koristiš history način, adresa je /unos bez #. Kopiraj stvarnu adresu u README.

 Drugi primjer | KvizPage.vue
#5. Naslov i komponenta iz dokumentacije
quasar new page KvizPage
Na quasar.dev otvori Vue Components → Card (QCard). U dokumentaciji pronađi primjer, pogledaj izvorni kod i prilagodi ga. Jednostavan primjer za vježbu:
<template>
  <q-page padding>
    <h4>Kviz</h4>
    <q-card>
      <q-card-section>
        Dobro došli u kviz!
      </q-card-section>
    </q-card>
  </q-page>
</template>
Dodavanje rute
{ path: 'kviz', component: () => import('pages/KvizPage.vue') }
Primjer cijelog osnovnog routes.js (ako koristiš postojeći MainLayout):
const routes = [
  {
    path: '/',
    component: () => import('layouts/MainLayout.vue'),
    children: [
      { path: '', component: () => import('pages/IndexPage.vue') },
      { path: 'kviz', component: () => import('pages/KvizPage.vue') }
    ]
  },
  {
    path: '/:catchAll(.*)*',
    component: () => import('pages/ErrorNotFound.vue')
  }
]
export default routes
U stvarnom projektu zadrži ostale postojeće rute. Pokreni quasar dev ako nije pokrenut, provjeri prikaz i zapiši stvarnu poveznicu u README.md, npr. http://localhost:9000/#/kviz.

 Oba primjera | Backend i RESTED
#6. Instalacija paketa i pokretanje backenda
Preuzmi index.js ili index2.js s Merlina i kopiraj ga u backend. Otvori novi terminal u korijenu repozitorija.
cd backend
npm init -y
Otvori dobivenu JS datoteku i pogledaj require(...) ili import naredbe. Instaliraj samo potrebne vanjske pakete. Primjer ako kod koristi express, cors i body-parser:
npm install express cors body-parser
node index.js
Za prvi primjer koristi node index2.js. Ako kod koristi mysql ili axios, instaliraj i odgovarajući paket. Ugrađeni moduli poput fs ne instaliraju se. Ako postoji package.json s ovisnostima, koristi npm install. Zapiši stvarne naredbe u README.
#7. Kako pronaći adresu i podatke za RESTED?
U dobivenom kodu pronađi app.listen (port), app.get/app.post/app.put/app.delete (metoda i ruta) te req.body, req.query ili req.params (očekivani podaci). Ne koristi adresu Quasar frontenda za pozivanje backenda.
Izvorni index.js i index2.js nisu priloženi, stoga su sljedeći port, ruta i podaci samo izmišljeni primjer za vježbu:
app.post('/api/unos', (req, res) => {
  res.json({ poruka: 'OK', ime: req.body.ime })
})
app.listen(3000)
U RESTED-u odaberi POST, upiši http://localhost:3000/api/unos, postavi Content-Type: application/json, a u JSON tijelo unesi:
{"ime": "Iva"}
Klikni Send Request. Provjeri status i tijelo odgovora. Za GET s req.query.ime koristi npr. /api/unos?ime=Iva, a za req.params.id i rutu /api/unos/:id koristi /api/unos/1. Metodu uvijek odredi prema kodu.
Napravi screenshot stvarnog zahtjeva i odgovora (Win + Shift + S), spremi ga uz README.md i u README upiši metodu, URL, poslane podatke, status i stvarnu poruku odgovora.

 Završetak i dodatno ponavljanje
#8. Spremanje na GitHub
Vrati se u korijen repozitorija (iz backend mape: cd ..). Provjeri da node_modules nije uključen u Git. U korijenski .gitignore po potrebi dodaj node_modules/ i .env.
git status
git add .
git commit -m "Provjera 2. ishoda"
git push
Ako Git traži identitet, postavi git config user.name "Ime Prezime" i git config user.email "email". Ako grana nema upstream, koristi git push -u origin main (ako je grana main). Na GitHubu provjeri da su README, screenshot, frontend i backend vidljivi.
Primjer završnog README.md
# Provjera 2.ishoda
Ime i prezime: [upiši]
Datum: [upiši]
Stranica: [stvarna poveznica]
Naredbe: [stvarno korištene naredbe]
API metoda i URL: [upiši]
Poslani podaci: [upiši]
Status i odgovor: [upiši]
![RESTED rezultat](rested.png)
Dodatne naredbe za svaki slučaj
pwd / ls / cd .. — trenutna mapa / sadržaj / nadređena mapa
node -v / npm -v — provjera verzija
git pull — povlačenje promjena postojećeg repozitorija
git remote -v — provjera udaljenog repozitorija
Ctrl + C — zaustavljanje poslužitelja
quasar build — izrada produkcijske SPA verzije u dist/spa
quasar new layout NazivLayout — kreiranje layouta
Provjera prije predaje: rade li stranica i ruta? Je li API testiran? Jesu li README i screenshot u korijenu? Jesu li promjene poslane na GitHub?
