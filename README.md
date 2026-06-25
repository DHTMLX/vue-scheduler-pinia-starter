# DHTMLX Vue Scheduler - Pinia Demo

This demo shows how to use **DHTMLX Vue Scheduler** with **Pinia**.

It focuses on wiring the Scheduler to a single Pinia store: the Scheduler UI edits events, view switching, and undo/redo.

**Related tutorial**:
[https://docs.dhtmlx.com/scheduler/integrations/vue/state/pinia/](https://docs.dhtmlx.com/scheduler/integrations/vue/state/pinia/)

## Features

- Day/week/month views
- Create/update/delete events via the Scheduler UI, stored in Pinia store
- Snapshot-based undo/redo for events and view changes

## How to start

Clone the repo and run

```bash
git clone https://github.com/DHTMLX/vue-scheduler-pinia-starter.git
cd vue-scheduler-pinia-starter
npm install
npm run dev
```

Open: http://localhost:5173

## Project structure

```
src/
  components/
    Scheduler.vue  <- <Scheduler /> component
  stores/
    schedulerStore.ts  <- Pinia store
  demoData.ts  <- minimal events array
  App.vue      <- mounts Scheduler
  main.ts
```

## License

The code in this repository is released under the **MIT** License.

`@dhx/vue-scheduler` and `@dhtmlx/trial-vue-scheduler` are commercial libraries - use them under a valid license or evaluation agreement.

## Useful links

- [Learn about DHTMLX Vue Scheduler](https://docs.dhtmlx.com/scheduler/integrations/vue/)
- [Learn about DHTMLX Scheduler](https://dhtmlx.com/docs/products/dhtmlxScheduler/)
- [Technical support](https://forum.dhtmlx.com/c/scheduler)
- [Online documentation](https://docs.dhtmlx.com/scheduler/)
