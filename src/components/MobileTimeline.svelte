<script>
  import {onMount} from 'svelte';
  import {slotsInfo} from "../lib/MainStore.js";
  import {validateSlots} from "../lib/mergeIntegrity.js";
  import {apiService} from "../lib/api.js";
  import {SPOT_DURATION, START_HOUR, END_HOUR} from "../lib/constants.js";

  export let zone;
  export let fromDate;
  export let selectedTag;
  export let typeFilter = [];

  const hourH = 48;
  const hourHeight = (END_HOUR - START_HOUR) * hourH;
  const dayNames = ['Вс', 'Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб'];

  let dayIndex = 0;
  let days = [];

  function getDateString(d) {
    return `${d.getFullYear()}-${(d.getMonth() + 1).toString().padStart(2, '0')}-${d.getDate().toString().padStart(2, '0')}`
  }

  function getInfoByKey(key) {
    let info = $slotsInfo[key]
    if (!info) {
      const time = key.split(' ')[1]
      return {key, length: 1, i: {h: +time.split(':')[0], m: +time.split(':')[1]}}
    }
    return info
  }

  function endTime(info) {
    let h = info.i.h, m = info.i.m + info.length * SPOT_DURATION
    h += Math.floor(m / 60)
    m = m % 60
    return `${h.toString().padStart(2, '0')}:${m.toString().padStart(2, '0')}`
  }

  function getTypeById(id) {
    return zone.types.find(t => t.id === id)
  }

  function dimmed(info) {
    if (typeFilter.length && (!info.type || !typeFilter.includes(info.type))) return true
    if (selectedTag && (!info.tags || !info.tags.includes(selectedTag.id))) return true
    return false
  }

  $: day = days[dayIndex]
  $: blocks = day && $slotsInfo ? buildBlocks(day) : []

  function buildBlocks(day) {
    const out = []
    let minute = START_HOUR * 60
    const endMinute = END_HOUR * 60

    while (minute < endMinute) {
      const h = Math.floor(minute / 60), m = minute % 60
      const key = `${day.date} ${h.toString().padStart(2, '0')}:${m.toString().padStart(2, '0')}`
      const info = getInfoByKey(key)

      if (info.h) {
        minute += SPOT_DURATION
        continue
      }

      const type = info.type ? getTypeById(info.type) : undefined
      out.push({
        key,
        top: (minute - START_HOUR * 60) / 60 * hourH,
        height: Math.max(info.length * SPOT_DURATION / 60 * hourH - 1, 12),
        from: `${h.toString().padStart(2, '0')}:${m.toString().padStart(2, '0')}`,
        to: endTime(info),
        color: type?.color,
        typeLabel: type?.label,
        dim: dimmed(info),
        length: info.length,
      })
      minute += info.length * SPOT_DURATION
    }
    return out
  }

  onMount(() => {
    const startDate = new Date(fromDate + 'T00:00:00')
    const maxDate = getDateString(new Date(startDate.getTime() + 7 * 24 * 60 * 60 * 1000))

    apiService.getSlots(zone.id, getDateString(startDate), maxDate).then(savedSlots => {
      const savedSlotsMap = Object.fromEntries(savedSlots.map(a => [a.key, a]))
      $slotsInfo = {...savedSlotsMap, ...$slotsInfo}
      const integrityIssues = validateSlots($slotsInfo)
      if (integrityIssues.length) console.warn(`[slots] ${integrityIssues.length} integrity issues`, integrityIssues)

      const built = []
      for (let i = 0; i < 7; i++) {
        const d = new Date(startDate.getTime() + i * 24 * 60 * 60 * 1000)
        built.push({date: getDateString(d), name: dayNames[d.getDay()], num: d.getDate()})
      }
      days = built
    })
  })
</script>

<main class="px-2 pb-4">
  <div class="flex gap-1 mb-2 sticky top-0 bg-white z-10 py-1">
    {#each days as d, i}
      <button class="flex-1 text-center rounded border py-1 text-xs {i === dayIndex ? 'bg-primary-700 text-white border-primary-700' : 'border-gray-300 text-gray-900 bg-white'}"
              on:click={()=>dayIndex = i}>
        <div>{d.name}</div>
        <div class="font-bold">{d.num}</div>
      </button>
    {/each}
  </div>

  {#if day}
    <div class="text-sm font-medium mb-1">{day.date}</div>
    <div class="relative border border-gray-200" style="height:{hourHeight}px">
      {#each Array(END_HOUR - START_HOUR) as _, h}
        <div class="absolute w-full border-t border-gray-200" style="top:{h * hourH}px">
          <span class="text-[10px] text-gray-400 pl-1">{(START_HOUR + h).toString().padStart(2, '0')}:00</span>
        </div>
      {/each}
      {#each blocks as b}
        <div class="absolute left-10 right-1 rounded-sm text-[10px] leading-tight text-white px-1 overflow-hidden {b.color ? 'border border-gray-400' : 'border-b border-gray-200'}"
             style="top:{b.top}px; height:{b.height}px; background:{b.color || '#f9fafb'}; {b.dim ? 'opacity:0.25' : ''}">
          {#if b.color}<span class="font-medium">{b.typeLabel}</span> {b.from}–{b.to}{/if}
        </div>
      {/each}
    </div>
  {/if}
</main>
