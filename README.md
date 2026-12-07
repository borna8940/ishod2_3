# ishod2_3
git clone https://github.com/borna8940/ishod2_3.git
cd ishod2_3
cd frontend
npm i -g @quasar/cli
npm init quasar
cd quasar-project
npm run dev
add PozdravPage.vue
{ path: 'pozdrav', component: () => import('@/pages/PozdravPage.vue') }
npm install express cors body-parser
node index.js
http://localhost:3000/zbroji (POST)
{
  "broj1":1,
  "broj2":17
}
18
Rezultat: 18
http://localhost:3000/zbroji (GET)
10