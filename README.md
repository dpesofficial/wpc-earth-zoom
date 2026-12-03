# WP Creative: Find Us in Sydney

A one-page scroll story. You start in space with a detailed globe and star constellations. Earth turns to Australia and zooms into Sydney. Then the world turns into golden lines: you drop past the WP Creative tower and ride a track through the client journey. After that you watch a site get built, see our clients on a 3D map of Australia, and spin through our work.

## Run it

```
python -m http.server 4333
```

Then open http://localhost:4333.

## Flow

1. **Space hero.** A dotted Earth with a faint grid, city lights, an orbit ring, a Sydney to Kathmandu arc. The earth starts turning as soon as you scroll.
2. **Zoom.** Earth turns to Sydney. Captions show for Australia, Sydney and Ultimo.
3. **The client journey.** You drop down a 140-unit golden wireframe tower, then ride a track through six stations: Arrive, WPO Audit, Stabilise, Diagnose, Optimise and Scale. Text only fades. A station bar shows where you are.
4. **How we build.** A building in golden edges goes up level by level.
5. **Clients across Australia.** A 3D dotted map. Pins rise city by city with a card of client case studies: Sydney, Melbourne, Brisbane, Canberra, Adelaide, then Australia-wide.
6. **Our work.** A ring of 13 curved site screens that loops forever. Scroll, drag (mouse or touch), use the arrows or the keyboard arrow keys. It also drifts on by itself when idle. Each links to its case study.

## Change it

| To change | Look for |
| --- | --- |
| Globe and journey timing | `SW`, `GCAP`, `DROP` and `jU` in the first script |
| Station spots | `ZS` (camera stop) and `LK` (landmark) in `buildOffice()` |
| Station words | `<article class="mk">` and the `.jb` station bar in the HTML |
| Tower and line world | `buildOffice()`. The tower is the `tw()` calls |
| Build captions | `STEPS` in the second script |
| Map cities and clients | `CITIES` in the last script |
| Work projects | `WORK` in the last script. Images live in `assets/img/work/` |

## Notes

- No map service. The globe, line world, build and map are drawn in code.
- Work images in `assets/img/work/` are the case study featured images from wpcreative.com.au. Client locations come from the case studies. Clients with no single home city sit under Australia-wide.
- `assets/img/founders.jpg` is no longer used and is local only, so don't commit it.
- Three.js r128 and its fat-line add-ons (MIT) are served from `assets/js`, so there are no third-party requests. The other 3D scenes are built straight after load, before the globe starts turning.
- 3D draws only while on screen. In the line world it only draws while you scroll.
- With reduced motion on, it shows the last station with all six station texts below it.
- Fonts are open licence (SIL OFL): DM Serif Display, Kaushan Script and Inter. The licensed brand fonts are not in this repo.
- All copy and case study figures come from wpcreative.com.au. Work images are from its case studies.
- The address shows as Ultimo, Sydney NSW 2007. The site lists two different suite numbers, so none is shown.
