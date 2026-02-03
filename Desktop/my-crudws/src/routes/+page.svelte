<svelte:options runes={false} />

<script lang="ts">
  type Person = {
    id: number;
    firstName: string;
    lastName: string;
    age: number;
  };

  let people: Person[] = [];

  let firstName = "";
  let lastName = "";
  let age = "";
  let editingId: number | null = null;

  function resetForm() {
    firstName = "";
    lastName = "";
    age = "";
    editingId = null;
  }

  function submitForm() {
    // DEBUG: uncomment to confirm it runs
    // console.log("submitForm fired", { firstName, lastName, age });

    if (!firstName.trim() || !lastName.trim() || !age.trim()) return;

    const parsedAge = Number(age);
    if (Number.isNaN(parsedAge) || parsedAge < 0) return;

    if (editingId !== null) {
      // UPDATE
      people = people.map((p) =>
        p.id === editingId
          ? { ...p, firstName: firstName.trim(), lastName: lastName.trim(), age: parsedAge }
          : p
      );
    } else {
      // CREATE
      people = [
        { id: Date.now(), firstName: firstName.trim(), lastName: lastName.trim(), age: parsedAge },
        ...people
      ];
    }

    resetForm();
  }

  function startEdit(person: Person) {
    firstName = person.firstName;
    lastName = person.lastName;
    age = String(person.age);
    editingId = person.id;
  }

  function deletePerson(id: number) {
    people = people.filter((p) => p.id !== id);
    if (editingId === id) resetForm();
  }
</script>

<div class="app">
  <header class="header">
    <h1>CRUD Application (Memory)</h1>
    <p>Create, read, update, and delete records stored in an in-memory array.</p>
  </header>

  <section class="card">
    <h2 class="sectionTitle">{editingId ? "Update Record" : "Create Record"}</h2>

    <div class="form">
      <div class="field">
        <label for="first">First name</label>
        <input id="first" placeholder="e.g., Carlos" bind:value={firstName} />
      </div>

      <div class="field">
        <label for="last">Last name</label>
        <input id="last" placeholder="e.g., Mallett" bind:value={lastName} />
      </div>

      <div class="field">
        <label for="age">Age</label>
        <input id="age" type="number" min="0" placeholder="e.g., 20" bind:value={age} />
      </div>

      <div class="actions">
        <button class="primary" type="button" on:click={submitForm}>
          {editingId ? "Update" : "Add"}
        </button>

        {#if editingId}
          <button class="ghost" type="button" on:click={resetForm}>
            Cancel
          </button>
        {/if}
      </div>
    </div>
  </section>

  <section class="card">
    <h2 class="sectionTitle">Data Table</h2>

    {#if people.length === 0}
      <p class="empty">No records yet. Add someone above.</p>
    {:else}
      <div class="tableWrap">
        <table class="table">
          <thead>
            <tr>
              <th>ID</th>
              <th>First name</th>
              <th>Last name</th>
              <th>Age</th>
              <th class="right">Actions</th>
            </tr>
          </thead>

          <tbody>
            {#each people as person (person.id)}
              <tr>
                <td class="mono">{person.id}</td>
                <td>{person.firstName}</td>
                <td>{person.lastName}</td>
                <td>{person.age}</td>
                <td class="right">
                  <button class="edit" type="button" on:click={() => startEdit(person)}>Edit</button>
                  <button class="delete" type="button" on:click={() => deletePerson(person.id)}>Delete</button>
                </td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>
    {/if}
  </section>
</div>

<style>
  :global(body) { margin: 0; background: #05010d; }

  .app{
    min-height:100vh; padding:48px 28px; color:#f5e9ff;
    font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;
    background:
      radial-gradient(circle at 20% 10%, rgba(124,58,237,.35), transparent 40%),
      radial-gradient(circle at 80% 20%, rgba(192,132,252,.25), transparent 45%),
      radial-gradient(circle at 30% 90%, rgba(99,102,241,.20), transparent 45%),
      linear-gradient(180deg,#090114 0%,#05010d 100%);
  }

  .header{ max-width:1000px; margin:0 auto 24px; }
  .header h1{ margin:0 0 8px; font-size:28px; color:#f1ddff;
    text-shadow:0 0 18px rgba(124,58,237,.35); }
  .header p{ margin:0; color:rgba(245,233,255,.75); }

  .card{
    max-width:1000px; margin:0 auto 18px; padding:18px;
    border-radius:14px; border:1px solid rgba(124,58,237,.28);
    background:rgba(14,4,28,.65);
    box-shadow:0 10px 30px rgba(0,0,0,.35);
    backdrop-filter: blur(6px);
  }

  .sectionTitle{ margin:0 0 14px; font-size:18px; color:#e9d5ff; }

  .form{
    display:grid; gap:14px;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    align-items:end;
  }

  .field{ display:flex; flex-direction:column; gap:6px; }
  label{ font-size:13px; color:rgba(245,233,255,.75); }

  input{
    padding:10px 12px; border-radius:10px;
    border:1px solid rgba(124,58,237,.45);
    background:rgba(10,1,23,.9); color:#fff; outline:none;
  }
  input::placeholder{ color:rgba(196,181,253,.6); }
  input:focus{
    border-color: rgba(192,132,252,.85);
    box-shadow: 0 0 0 4px rgba(124,58,237,.22);
  }

  .actions{ display:flex; gap:10px; justify-content:flex-end; }

  button{
    border:none; cursor:pointer; border-radius:10px;
    padding:10px 14px; color:#fff; font-weight:650;
    transition: transform 120ms ease, opacity 120ms ease;
  }
  button:active{ transform: scale(.97); }

  .primary{ background: linear-gradient(135deg,#7c3aed,#c084fc); }
  .ghost{
    background: rgba(255,255,255,.06);
    border: 1px solid rgba(124,58,237,.35);
    color:#e9d5ff;
  }

  .empty{ margin:0; color:rgba(245,233,255,.7); }

  .tableWrap{ overflow-x:auto; border-radius:12px; border:1px solid rgba(124,58,237,.22); }
  .table{ width:100%; border-collapse:collapse; min-width:720px; background:rgba(5,1,13,.55); }
  th,td{ padding:12px; text-align:left; border-bottom:1px solid rgba(124,58,237,.18); }
  th{ background:rgba(46,16,101,.55); color:#f1ddff; font-size:13px; }
  tbody tr:hover{ background: rgba(124,58,237,.12); }

  .mono{ font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace; }
  .right{ text-align:right; white-space:nowrap; }

  .edit{ background: linear-gradient(135deg,#6366f1,#a78bfa); margin-right:8px; }
  .delete{ background: linear-gradient(135deg,#a21caf,#ec4899); }

  @media (max-width: 900px){
    .form{ grid-template-columns: 1fr; }
    .actions{ justify-content:flex-start; }
  }
</style>
