<script>
  import { writable } from 'svelte/store';

  const people = writable([
    { id: 1, firstName: "John", lastName: "Smith", age: 25 },
    { id: 2, firstName: "Ann", lastName: "Johnson", age: 30 }
  ]);


  let formData = { firstName: '', lastName: '', age: '' };
  let editingId = null;

  function saveRecord() {
    if (!formData.firstName || !formData.lastName || !formData.age) {
      alert("please fill in all fields");
      return;
    }

    people.update(list => {
      if (editingId) {
        return list.map(p => p.id === editingId ? { ...formData, id: editingId } : p);
      } else {
        const newId = list.length > 0 ? Math.max(...list.map(p => p.id)) + 1 : 1;
        return [...list, { ...formData, id: newId }];
      }
    });
    resetForm();
  }

  function deleteRecord(id) {
    people.update(list => list.filter(p => p.id !== id));
    if (editingId === id) resetForm();
  }

  function editRecord(person) {
    formData = { ...person };
    editingId = person.id;
  }

  function resetForm() {
    formData = { firstName: '', lastName: '', age: '' };
    editingId = null;
  }
</script>

<main class="min-h-screen bg-gray-50 p-8 font-sans">
  <div class="max-w-4xl mx-auto space-y-8">
    
    <header class="flex justify-between items-center">
      <h1 class="text-3xl font-extrabold text-gray-900 tracking-tight">People Management System</h1>
      <span class="bg-blue-100 text-blue-800 text-xs font-medium px-2.5 py-0.5 rounded-full">In-memory mode</span>
    </header>

    <section class="bg-white p-6 rounded-xl shadow-sm border border-gray-200">
      <h2 class="text-lg font-bold mb-4 text-gray-700">
        {editingId ? 'Edit' : '➕ Add New'} people record
      </h2>
      <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
        <input bind:value={formData.firstName} placeholder="First Name" class="p-2 border rounded-lg focus:ring-2 focus:ring-blue-500 outline-none" />
        <input bind:value={formData.lastName} placeholder="Last Name" class="p-2 border rounded-lg focus:ring-2 focus:ring-blue-500 outline-none" />
        <input bind:value={formData.age} type="number" placeholder="Age" class="p-2 border rounded-lg focus:ring-2 focus:ring-blue-500 outline-none" />
        
        <div class="flex gap-2">
          <button on:click={saveRecord} class="flex-1 bg-blue-600 text-white font-bold py-2 rounded-lg hover:bg-blue-700 transition">
            {editingId ? 'New' : 'Add'} Record
          </button>
          {#if editingId}
            <button on:click={resetForm} class="bg-gray-100 text-gray-600 px-4 py-2 rounded-lg hover:bg-gray-200">Cancel</button>
          {/if}
        </div>
      </div>
    </section>

    <section class="bg-white rounded-xl shadow-sm border border-gray-200 overflow-hidden">
      <table class="w-full text-left">
        <thead class="bg-gray-50 border-b">
          <tr>
            <th class="px-6 py-4 text-sm font-semibold text-gray-600">ID</th>
            <th class="px-6 py-4 text-sm font-semibold text-gray-600">Name</th>
            <th class="px-6 py-4 text-sm font-semibold text-gray-600">Age</th>
            <th class="px-6 py-4 text-sm font-semibold text-gray-600 text-right"> </th>
          </tr>
        </thead>
        <tbody class="divide-y divide-gray-100">
          {#each $people as person (person.id)}
            <tr class="hover:bg-blue-50/30 transition">
              <td class="px-6 py-4 text-sm text-gray-400 font-mono">#{person.id}</td>
              <td class="px-6 py-4 font-medium text-gray-800">{person.firstName} {person.lastName}</td>
              <td class="px-6 py-4 text-gray-600">{person.age}</td>
              <td class="px-6 py-4 text-right space-x-4">
                <button on:click={() => editRecord(person)} class="text-blue-600 hover:text-blue-800 font-medium">Edit</button>
                <button on:click={() => deleteRecord(person.id)} class="text-red-500 hover:text-red-700 font-medium">Delete</button>
              </td>
            </tr>
          {:else}
            <tr>
              <td colspan="4" class="px-6 py-12 text-center text-gray-400 italic">No members found</td>
            </tr>
          {/each}
        </tbody>
      </table>
    </section>
  </div>
</main>