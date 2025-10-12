<script lang="ts">
  import { onMount } from "svelte";

  import type { Member, Stamp } from "~/content.config";
  import { getRandomItem } from "~/utilities";

  import BandoriStamp from "./bandori-stamp.svelte";
  import StampBrowser from "./stamp-browser.svelte";
  import StampRoomConfig from "./stamp-room-config.svelte";
  import { initializeRoom, room } from "./stamp-room.svelte";
  import { isFiltered } from "./state-filter.svelte";
  import { displayStamp, playground } from "./state-playground.svelte";
  import { loadStamp } from "./utilities";

  interface Props {
    members: Member[];
    stamps: Stamp[];
  }

  const { members, stamps }: Props = $props();
  const voicedStamps = $derived(stamps.filter(({ voiced }) => voiced));

  const showRandomStamp = async (voiced: boolean) => {
    const stamp = getRandomItem(
      (voiced ? voicedStamps : stamps).filter(
        (stamp) => !isFiltered(stamp.stampId.slice(6, 9), members),
      ),
    );

    room.send(stamp);
    const loaded = await loadStamp(stamp);
    if (room.id === undefined) displayStamp(loaded);
    else displayStamp({ ...loaded, sender: room.self });
  };

  onMount(() => {
    const roomId = new URL(document.URL).searchParams.get("room") ?? undefined;
    if (roomId === undefined) return;

    const cleanupPromise = initializeRoom(roomId);
    return async () => {
      const cleanup = await cleanupPromise;
      cleanup();
    };
  });
</script>

<div class="absolute inset-0 flex flex-col items-center justify-center gap-4">
  {#if room.id}
    <div class="flex flex-col gap-2 sm:gap-x-4">
      <div class="join">
        <div class="indicator indicator-start">
          <span class="indicator-item badge badge-soft badge-info font-medium">
            {Object.keys(room.participants).length}
          </span>
          <button
            popovertarget="room-participants-popover"
            style="anchor-name: --room-participants-popover-anchor"
            class="btn btn-primary join-item flex-1 font-medium"
          >
            Room "{room.id}"
          </button>
        </div>

        <ul
          popover
          id="room-participants-popover"
          style="position-anchor: --room-participants-popover-anchor"
          class="dropdown dropdown-top menu bg-base-200 text-accent rounded-box mb-2 max-h-32 overflow-y-auto shadow-sm"
        >
          {#each Object.entries(room.participants) as [key, { displayName }], idx}
            <li
              class="block max-w-32 overflow-x-hidden text-ellipsis whitespace-nowrap"
            >
              {idx + 1} - {room.self.id === key
                ? `${displayName} (You)`
                : displayName}
            </li>
          {/each}
        </ul>

        <StampRoomConfig />
      </div>
    </div>
  {/if}

  <div
    class={[
      "flex flex-col gap-4 transition-transform",
      // room.id ? "-translate-y-1/5" : "-translate-y-1/2",
    ]}
  >
    <button onclick={() => showRandomStamp(false)} class="btn btn-accent"
      >{room.id ? "Send" : "Show"} Random</button
    >
    <button onclick={() => showRandomStamp(true)} class="btn btn-accent"
      >{room.id ? "Send" : "Show"} Random Voiced</button
    >

    <StampBrowser {members} {stamps} />
  </div>
</div>

<div class="pointer-events-none absolute inset-0">
  {#each Object.values(playground.displayedStamps) as props (props.id)}
    <BandoriStamp {...props} />
  {/each}
</div>
