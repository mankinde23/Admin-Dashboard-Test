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
    transition:
      background 0.3s,
      color 0.3s;
  }

  :global(.dark) {
    background: #0f172a;
    color: #e2e8f0;
  }

  .wrapper {
    max-width: 1000px;
    margin: 2rem auto;
    padding: 0 1rem;
    padding: 2rem;
  }

  header {
    display: flex;
    justify-content: space-between;
    align-items: center;

    /* margin-bottom: 2rem;
    margin-top: 2rem; */
  }

  h1 {
    font-size: 2.2rem;
    font-weight: 700;
    color: #1e293b;
    margin-right: 1rem;
  }
  .dark h1 {
    color: #f1f5f9;
  }

  .controls {
    display: flex;
    gap: 1rem;
  }

  .toggle-theme,
  .add-btn,
  .save {
    padding: 0.7rem 1.4rem;
    border: none;
    border-radius: 8px;
    font-weight: 600 1rem/1 system-ui;
    cursor: pointer;
    transition: all 0.2s;
  }

  .add-btn,
  .save {
    background: #3b82f6;
    color: white;
  }
  .add-btn:hover,
  .save:hover {
    background: #2563eb;
    transform: translateY(-1px);
  }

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
    max-width: 500px;
    padding: 0.9rem 1.2rem;
    font-size: 1rem;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    margin-bottom: 2rem;
  }
  .search:focus {
    outline: none;
    border-color: #3b82f6;
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
  }
  .dark .search {
    background: #1e293b;
    border-color: #334155;
    color: white;
  }

  .table-container {
    background: white;
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
  }
  .dark .table-container {
    background: #1e293b;
  }

  table {
    width: 100%;
    border-collapse: collapse;
  }
  th {
    background: #f1f5f9;
    padding: 1.2rem;
    text-align: left;
    font-weight: 600;
    color: #334155;
  }
  .dark th {
    background: #334155;
    color: #cbd5e1;
  }

  td {
    padding: 1.2rem;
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
    padding: 0.4rem 0.9rem;
    border-radius: 2rem;
    font-size: 0.85rem;
    font-weight: 600;
  }
  .admin {
    background: #f3e8ff;
    color: #9333ea;
  }
  .editor {
    background: #dbeafe;
    color: #1d4ed8;
  }
  .viewer {
    background: #f3f4f6;
    color: #4b5563;
  }

  .action {
    padding: 0.4rem 0.8rem;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-size: 0.9rem;
  }
  .edit {
    background: #dbeafe;
    color: #1d4ed8;
  }
  .delete {
    background: #fee2e2;
    color: #dc2626;
  }

  .no-data {
    text-align: center;
    padding: 3rem;
    color: #94a3b8;
    font-style: italic;
  }

  .overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.7);
    display: flex;
    align-items: center;
    justify-content: center;
    animation: fade 0.3s;
  }

  .modal {
    background: white;
    padding: 2.5rem;
    border-radius: 16px;
    width: 90%;
    max-width: 500px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
    animation: pop 0.4s ease-out;
  }
  .dark .modal {
    background: #1e293b;
  }

  .modal h2 {
    margin: 0 0 1.5rem;
    font-size: 1.8rem;
    color: #1e293b;
  }
  .dark .modal h2 {
    color: #f1f5f9;
  }

  .modal label {
    display: block;
    margin-bottom: 1.4rem;
  }
  .modal span {
    margin-bottom: 0.5rem;
    font-weight: 600;
    color: #475569;
  }
  .dark .modal span {
    color: #cbd5e1;
  }

  /* Now inputs perfectly respect the modal padding */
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
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.2);
  }
  .dark .modal input,
  .dark .modal select {
    background: #334155;
    border-color: #475569;
    color: white;
  }

  .form-actions {
    display: flex;
    justify-content: flex-end;
    gap: 1rem;
    margin-top: 1.5rem;
  }

  @keyframes fade {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }
  @keyframes pop {
    from {
      opacity: 0;
      transform: scale(0.9);
    }
    to {
      opacity: 1;
      transform: scale(1);
    }
  }
</style>
