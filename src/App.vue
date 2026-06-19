<template>
  <div class="container">
    <div class="depense">
      <input type="text" v-model="NomDepense" placeholder="nom de la dépense" />
      <input
        type="number"
        v-model.number="valDepense"
        placeholder="valeur de la dépense"
      />
      <button @click="ajouterDepense">+ Nouvelle dépense</button>
    </div>
    <div v-if="listeDepense.length < 1">
      <p>pas de dépenses ce mois ci</p>
    </div>
    <div v-else class="affichage">
      <p v-for="depense in listeDepense" :key="depense.date">
        le nom de la dépense est : {{ depense.title }} <br />
        le prix est : {{ depense.price }} <br />
        et la date : {{ depense.date }}
      </p>
    </div>
    <div class="gain">
      <input type="text" v-model="NomGain" placeholder="nom du gain" />
      <input type="text" v-model="valGain" placeholder="valeur du gain perçu" />
      <button @click="ajouterGain">+ Nouveau gain</button>
    </div>
    <div v-if="listeGains.length < 1">
      <p>pas de gains ce mois ci</p>
    </div>
    <div v-else v-for="gains in listeGains" :key="gains">
      <p v-for="gains in listeGains" :key="gains">
        le nom du gain est : {{ gains.title }} <br />
        le prix est : {{ gains.price }} <br />
        et la date : {{ gains.date }}
      </p>
    </div>
    <p>moyenne des dépenses : {{ moyDepense }}</p>
    <p>moyenne des gains : {{ moyGains }}</p>
  </div>
</template>

<script setup>
import { computed, ref } from "vue";
// variable réactive
const listeDepense = ref([]);
const valDepense = ref(null);
const NomDepense = ref("");
// fonction pour ajouter une dépense
const ajouterDepense = () => {
  const prix = Number(valDepense.value);

  if (!prix || NomDepense.value.trim() === "") return;

  listeDepense.value.push({
    title: NomDepense.value,
    price: prix,
    date: Date.now(),
  });
  NomDepense.value = "";
  valDepense.value = null;
};

// variable des gains
const listeGains = ref([]);
const valGain = ref(null);
const NomGain = ref("");

// fonction pour ajouter un gain
const ajouterGain = () => {
  if (valGain.value.trim() === null || NomGain.value.trim() === "") return;
  listeGains.value.push({
    title: NomGain.value,
    price: valGain.value,
    date: Date.now(),
  });
  NomGain.value = "";
  valGain.value = null;
};
// moyenne des dépenses
const moyDepense = computed(() => {
  if (listeDepense.value.length === 0) return 0;

  const somme = listeDepense.value.reduce((sum, item) => sum + item.price, 0);
  const moyenne = somme / listeDepense.value.length
  return moyenne;
});
// moyenne de gains
const moyGains = computed(()=>{
  if(listeGains.value.length === 0) return 0;
  const somme = listeGains.value.reduce((sum,items)=> sum + items.price,0)
  const moyenne = somme/listeGains.value.length
  return moyenne;
})
</script>

<style>
:root {
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  color: #1f2937;
  background: #f3f4f6;
}

body {
  min-width: 320px;
  min-height: 100vh;
  background:
    linear-gradient(135deg, rgba(14, 165, 233, 0.12), transparent 34%),
    linear-gradient(315deg, rgba(34, 197, 94, 0.11), transparent 30%),
    #f3f4f6;
}

button,
input {
  font: inherit;
}

button {
  border: 0;
  cursor: pointer;
}

#app {
  width: 100%;
  min-height: 100vh;
  padding: 32px 16px;
}

.container {
  width: min(100%, 980px);
  margin: 0 auto;
  display: grid;
  gap: 18px;
  padding: 24px;
  border: 1px solid rgba(148, 163, 184, 0.28);
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.92);
  box-shadow: 0 24px 70px rgba(15, 23, 42, 0.12);
}

.container::before {
  content: "Suivi mensuel";
  display: block;
  margin-bottom: 4px;
  color: #0f172a;
  font-size: clamp(1.65rem, 4vw, 2.45rem);
  font-weight: 800;
  line-height: 1.1;
}

.depense,
.gain {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(150px, 220px) auto;
  gap: 12px;
  align-items: end;
  padding: 18px;
  border: 1px solid #e5e7eb;
  border-radius: 14px;
  background: #ffffff;
}

.depense::before,
.gain::before {
  grid-column: 1 / -1;
  color: #475569;
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.depense::before {
  content: "Dépenses";
}

.gain::before {
  content: "Gains";
}

input {
  width: 100%;
  min-height: 46px;
  padding: 12px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  color: #0f172a;
  background: #f8fafc;
  outline: none;
  transition: border-color 160ms ease, box-shadow 160ms ease, background 160ms ease;
}

input::placeholder {
  color: #64748b;
}

input:focus {
  border-color: #0ea5e9;
  background: #ffffff;
  box-shadow: 0 0 0 4px rgba(14, 165, 233, 0.16);
}

button {
  min-height: 46px;
  padding: 0 18px;
  border-radius: 10px;
  color: #ffffff;
  font-weight: 750;
  white-space: nowrap;
  background: #0f172a;
  box-shadow: 0 10px 20px rgba(15, 23, 42, 0.18);
  transition: transform 160ms ease, box-shadow 160ms ease, background 160ms ease;
}

button:hover {
  background: #1e293b;
  box-shadow: 0 14px 26px rgba(15, 23, 42, 0.22);
  transform: translateY(-1px);
}

button:active {
  transform: translateY(0);
}

.affichage,
.container > div:not(.depense):not(.gain):not(.affichage) {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 12px;
}

.affichage p,
.container > div:not(.depense):not(.gain):not(.affichage) p {
  padding: 16px;
  border: 1px solid #e2e8f0;
  border-left: 5px solid #0ea5e9;
  border-radius: 12px;
  color: #334155;
  line-height: 1.65;
  background: #ffffff;
  box-shadow: 0 10px 24px rgba(15, 23, 42, 0.06);
}

.container > div:not(.depense):not(.gain):not(.affichage) p {
  border-left-color: #22c55e;
}

.container > div:not(.depense):not(.gain):not(.affichage):has(p:only-child) p {
  border-left-color: #94a3b8;
  color: #64748b;
  background: #f8fafc;
  box-shadow: none;
}

.container > p {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 14px;
  padding: 16px 18px;
  border-radius: 12px;
  color: #0f172a;
  font-weight: 800;
  background: #eef6ff;
  border: 1px solid #bfdbfe;
}

.container > p:last-child {
  background: #ecfdf5;
  border-color: #bbf7d0;
}

@media (max-width: 760px) {
  #app {
    padding: 20px 12px;
  }

  .container {
    padding: 18px;
    border-radius: 14px;
  }

  .depense,
  .gain {
    grid-template-columns: 1fr;
    padding: 14px;
  }

  button {
    width: 100%;
  }

  .affichage,
  .container > div:not(.depense):not(.gain):not(.affichage) {
    grid-template-columns: 1fr;
  }

  .container > p {
    display: block;
    line-height: 1.5;
  }
}
</style>

