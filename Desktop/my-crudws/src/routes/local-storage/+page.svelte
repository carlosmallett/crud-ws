<svelte:options runes={false} />

<script lang="ts">
  import { onMount } from "svelte";

  type Person = {
    id: number;
    firstName: string;
    lastName: string;
    age: number;
  };

  const STORAGE_KEY = "people-data";

  let people: Person[] = [];

  let firstName = "";
  let lastName = "";
  let age = "";
  let editingId: number | null = null;

  // Load from localStorage on page load
  onMount(() => {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved) {
      people = JSON.parse(saved);
    }
  });

  // Save to localStorage whenever people changes
  function persist() {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(people));
  }

  function resetForm() {
    firstName = "";
    lastName = "";
    age = "";
    editingId = null;
  }

  function submitForm() {
    if (!firstName || !lastName || !age) return;

    const parsedAge = Number(age);
    if (Number.isNaN(parsedAge)) return;

    if (editingId !== null) {
      people = people.map((p) =>
        p.id === editingId
          ? { ...p, firstName, lastName, age: parsedAge }
          : p
      );
    } else {
      people = [
        { id: Date.now(), firstName, lastName, age: parsedAge },
        ...people
      ];
    }

    persist();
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
    persist();
    if (editingId === id) resetForm();
  }
</script>
