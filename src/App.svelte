<script>
  import { onMount } from "svelte";
  import { writable } from "svelte/store";

  const users = writable([]);
  const darkMode = writable(false);
  const searchTerm = writable("");
  const showModal = writable(false);
  const editingUser = writable(null);

  let filteredUsers = [];

  const defaultUsers = [
    { id: 1, name: "John Doe", email: "john@example.com", role: "Admin" },
    { id: 2, name: "Jane Smith", email: "jane@example.com", role: "Editor" },
    { id: 3, name: "Bob Johnson", email: "bob@example.com", role: "Viewer" },
  ];

  onMount(() => {
    const savedUsers = localStorage.getItem("users");
    const savedDark = localStorage.getItem("darkMode");

    if (savedUsers) {
      users.set(JSON.parse(savedUsers));
    } else {
      users.set(defaultUsers);
    }

    if (savedDark === "true") {
      darkMode.set(true);
    }
  });

  users.subscribe((value) => {
    localStorage.setItem("users", JSON.stringify(value));
  });

  // Fixed: convert boolean to string
  darkMode.subscribe((value) => {
    localStorage.setItem("darkMode", String(value));
    document.documentElement.classList.toggle("dark", value);
  });

  $: filteredUsers = $users.filter(
    (user) =>
      user.name.toLowerCase().includes($searchTerm.toLowerCase()) ||
      user.email.toLowerCase().includes($searchTerm.toLowerCase())
  );

  function addUser() {
    editingUser.set(null);
    showModal.set(true);
  }

  function editUser(user) {
    editingUser.set({ ...user });
    showModal.set(true);
  }

  function deleteUser(id) {
    if (confirm("Delete this user?")) {
      users.update((list) => list.filter((u) => u.id !== id));
    }
  }

  function saveUser(e) {
    const form = e.target;
    const name = form.name.value.trim();
    const email = form.email.value.trim();
    const role = form.role.value;

    if (!name || !email) {
      alert("Name and email are required!");
      return;
    }

    if ($editingUser) {
      users.update((list) =>
        list.map((u) =>
          u.id === $editingUser.id ? { ...u, name, email, role } : u
        )
      );
    } else {
      users.update((list) => [...list, { id: Date.now(), name, email, role }]);
    }

    showModal.set(false);
    form.reset();
  }

  function toggleDarkMode() {
    darkMode.update((v) => !v);
  }
</script>

<main class:dark={$darkMode}>
  <div class="wrapper">
    <header>
      <h1>User Management</h1>
      <div class="controls">
        <button on:click={toggleDarkMode} class="toggle-theme">
          {$darkMode ? "Light Mode" : "Dark Mode"}
        </button>
        <button on:click={addUser} class="add-btn"> + Add User </button>
      </div>
    </header>

    <input
      type="text"
      placeholder="Search users..."
      bind:value={$searchTerm}
      class="search"
    />

    <div class="table-container">
      <table>
        <thead>
          <tr>
            <th>Name</th>
            <th>Email</th>
            <th>Role</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          {#each filteredUsers as user (user.id)}
            <tr>
              <td><strong>{user.name}</strong></td>
              <td>{user.email}</td>
              <td>
                <span class="badge {user.role.toLowerCase()}">{user.role}</span>
              </td>
              <td>
                <button on:click={() => editUser(user)} class="action edit"
                  >Edit</button
                >
                <button
                  on:click={() => deleteUser(user.id)}
                  class="action delete">Delete</button
                >
              </td>
            </tr>
          {:else}
            <tr><td colspan="4" class="no-data">No users found</td></tr>
          {/each}
        </tbody>
      </table>
    </div>
  </div>

  {#if $showModal}
    <div class="overlay" on:click={() => showModal.set(false)}>
      <div class="modal" on:click|stopPropagation>
        <h2>{$editingUser ? "Edit User" : "Add New User"}</h2>
        <form on:submit|preventDefault={saveUser}>
          <label>
            <span>Name</span>
            <input name="name" value={$editingUser?.name || ""} required />
          </label>
          <label>
            <span>Email</span>
            <input
              name="email"
              type="email"
              value={$editingUser?.email || ""}
              required
            />
          </label>
          <label>
            <span>Role</span>
            <select name="role">
              <option value="Admin" selected={$editingUser?.role === "Admin"}
                >Admin</option
              >
              <option value="Editor" selected={$editingUser?.role === "Editor"}
                >Editor</option
              >
              <option
                value="Viewer"
                selected={!$editingUser || $editingUser?.role === "Viewer"}
                >Viewer</option
              >
            </select>
          </label>

          <div class="form-actions">
            <button type="button" on:click={() => showModal.set(false)}
              >Cancel</button
            >
            <button type="submit" class="save">
              {$editingUser ? "Update" : "Add"} User
            </button>
          </div>
        </form>
      </div>
    </div>
  {/if}
</main>
<style>
  :global(*) {
    box-sizing: border-box;
  }

  :global(body) {
    margin: 0;
    font-family: "Segoe UI", system-ui, sans-serif;
    background: #f8fafc;
    color: #1e293b;
    min-height: 100vh;
  }



  :global(.dark) {
    background: #0f172a;
    color: #e2e8f0;
  }

  .wrapper {
    width: 100%;
    min-height: 100vh;
    padding: 1rem;
    margin: 0;
  }

  @media (min-width: 640px) {
    .wrapper {
      max-width: 1100px;
      margin: 0 auto;
      padding: 2rem;
    }
  }

  header {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    align-items: center;
    text-align: center;
    margin-bottom: 2rem;
  }

  h1 {
    font-size: 2rem;
    font-weight: 700;
    color: #1e293b;
    margin: 0;
  }
  .dark h1 { color: #f1f5f9; }

  .controls {
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
    justify-content: center;
  }

  @media (min-width: 640px) {
    header {
      flex-direction: row;
      justify-content: space-between;
      align-items: center;
      text-align: left;
    }
    .controls { justify-content: flex-end; }
  }

  .toggle-theme,
  .add-btn,
  .save {
    padding: 0.7rem 1.3rem;
    border: none;
    border-radius: 10px;
    font-weight: 600;
    cursor: pointer;
    font-size: 0.95rem;
  }

  .add-btn, .save {
    background: #3b82f6;
    color: white;
  }
  .add-btn:hover, .save:hover { background: #2563eb; }

  .toggle-theme {
    background: #e2e8f0;
    color: #334155;
  }
  .dark .toggle-theme {
    background: #334155;
    color: #e2e8f0;
  }

  .search {
    width: 100%;
    padding: 0.9rem 1rem;
    font-size: 1rem;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    margin-bottom: 2rem;
  }
  .search:focus {
    outline: none;
    border-color: #3b82f6;
    box-shadow: 0 0 0 4px rgba(59,130,246,0.2);
  }
  .dark .search {
    background: #1e293b;
    border-color: #334155;
    color: white;
  }

  .table-container {
    background: white;
    border-radius: 16px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
  }
  .dark .table-container { background: #1e293b; }

  table {
    width: 100%;
    border-collapse: collapse;
  }

  th, td {
    padding: 1rem;
    text-align: left;
  }

  th {
    background: #f1f5f9;
    font-weight: 600;
    color: #334155;
  }
  .dark th {
    background: #334155;
    color: #cbd5e1;
  }

  td {
    border-bottom: 1px solid #e2e8f0;
  }
  .dark td {
    border-color: #334155;
  }

  tr:hover {
    background: #f8fafc;
  }
  .dark tr:hover {
    background: #334155;
  }

  .badge {
    padding: 0.35rem 0.8rem;
    border-radius: 2rem;
    font-size: 0.8rem;
    font-weight: 600;
  }
  .admin  { background: #f3e8ff; color: #9333ea; }
  .editor { background: #dbeafe; color: #1d4ed8; }
  .viewer { background: #f3f4f6; color: #4b5563; }

  .action {
    padding: 0.5rem 0.9rem;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 0.9rem;
    font-weight: 500;
  }
  .edit   { background: #dbeafe; color: #1d4ed8; }

  .delete { background: #fee2e2; color: #dc2626;   }

  .no-data {
    text-align: center;
    padding: 4rem 1rem;
    color: #94a3b8;
    font-style: italic;
  }

  .overlay {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.75);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1rem;
  }

  .modal {
    background: white;
    padding: 2rem;
    border-radius: 16px;
    width: 95%;
    max-width: 500px;
    box-shadow: 0 25px 50px rgba(0,0,0,0.25);
  }
  .dark .modal { background: #1e293b; }

  .modal h2 {
    margin: 0 0 1.5rem;
    font-size: 1.7rem;
    color: #1e293b;
    text-align: center;
  }
  .dark .modal h2 { color: #f1f5f9; }

  .modal label { display: block; margin-bottom: 1.3rem; }
  .modal span {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: 600;
    color: #475569;
  }
  .dark .modal span { color: #cbd5e1; }

  .modal input,
  .modal select {
    width: 100%;
    padding: 0.9rem 1rem;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    font-size: 1rem;
  }
  .modal input:focus,
  .modal select:focus {
    outline: none;
    border-color: #3b82f6;
    box-shadow: 0 0 0 4px rgba(59,130,246,0.25);
  }


  .dark .modal input,
  .dark .modal select {
    background: #334155;
    border-color: #475569;
    color: white;
  }

  .form-actions {
    display: flex;
    gap: 1rem;
    justify-content: flex-end;
    margin-top: 1.5rem;
    flex-wrap: wrap;
  }
</style>