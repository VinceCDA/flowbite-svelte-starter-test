<script lang="ts">
    import { onMount } from "svelte";
  import { Table, TableBody, TableBodyCell, TableBodyRow, TableHead, TableHeadCell } from "flowbite-svelte";
  import { DarkMode } from "flowbite-svelte";
  let data: any[] | null | undefined = [];
    async function fetchData() {
    try {
      const response = await fetch("https://localhost:7214/user", {
        method: "GET",
      });
      const result = await response.json();
      data = result;
      console.log(result);
    } catch (error) {
      console.error("Erreur lors de la récupération des données :", error);
    }
  }
  onMount(fetchData);
</script>
<div>
  	<Table>
  <TableHead>
    <TableHeadCell>Email</TableHeadCell>
    <TableHeadCell>Pseudo</TableHeadCell>
    <TableHeadCell>Id</TableHeadCell>
    <TableHeadCell>CreatedAt</TableHeadCell>
  </TableHead>
  <TableBody>
  {#each data as item}
      <TableBodyRow>
        <TableBodyCell>{item.email}</TableBodyCell>
        <TableBodyCell>{item.pseudo}</TableBodyCell>
        <TableBodyCell>{item.id}</TableBodyCell>
        <TableBodyCell>{item.createdAt}</TableBodyCell>
      </TableBodyRow>
  {/each}
  </TableBody>
</Table>
</div>

<DarkMode />