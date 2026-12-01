<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->
<script lang="ts">
  import Field from '$lib/components/Field.svelte';
  import Segmented from '$lib/components/Segmented.svelte';
  import Switch from '$lib/components/Switch.svelte';
  import Row from '$lib/components/Row.svelte';
  import { recipe } from '$lib/state/recipe.svelte';

  const d = $derived(recipe.value!.destination);
</script>

<div class="details">
  {#if d.mode === 'beside'}
    <p class="note">New files go next to the originals. One that would land on its own original counts as a name already taken, below. Change names on the Name screen.</p>
  {:else if d.mode === 'subfolder'}
    <Row label="Subfolder" note="Made beside each original.">
      <Field label="Subfolder name" value={d.folder ?? 'Wrangled'} oninput={e => (d.folder = e.currentTarget.value || 'Wrangled')} />
    </Row>
  {:else if d.mode === 'folder'}
    <Row label="Folder" note="Subfolders are kept inside it. Press Folder… again to choose another.">
      <Field label="Folder to save into" value={d.folder ?? ''} readonly />
    </Row>
  {:else}
    <p class="note">Originals are replaced in place. They stay in the undo store for 30 days.</p>
  {/if}
  <Row label="Name taken">
    <Segmented label="When a name is taken" neutral value={d.on_conflict} onchange={v => (d.on_conflict = v)}
      options={[{ id: 'number', label: 'Add -2', title: 'Add -2, -3 and so on' }, { id: 'skip', label: 'Skip', title: 'Leave that image out' }, { id: 'overwrite', label: 'Overwrite', title: 'Write over the file that’s there. Never over an original unless Save to is Replace' }]} />
  </Row>
  <Switch plate label="Keep each file’s date" on={d.keep_dates} onchange={on => (d.keep_dates = on)} title="New files get the original’s modified date" />
</div>
