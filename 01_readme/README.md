# Evidence: directional turns, multi-angle cameras, mobile safe areas (2026-11-29)

No Colab, no full render. Local Blender only, sequential.

| file | what |
|---|---|
| directional_sprite_sheet.png | Sam and Omar: 3/4 L .. front .. 3/4 R .. profile, all drawings incl. yaw 25/50/75 |
| before_after_turns.png | matched turn windows, character-cropped: BEFORE squash (P4-04c5db2bec) vs AFTER directional (P4-8294bb4fa9) |
| before_*.mp4 / after_*.mp4 | low-res (360 px) solid-view turn clips from the same frames |
| before_solid/, after_solid/ | the Workbench solid frames (50 %) |
| per_frame_turn_qc.md / .csv | every frame of the three turn windows: heading, relative angle, direction class, drawing, mirror, planted-foot move (physical legs), environment contacts, findings |
| cafe_flicker/ | Free Coffee Tomorrow f225-227 graded full-res stills + qc.flicker --window result (PASS 0.0 %) |
| regression/ | preflight runs of intermediate builds that the directional regression fixtures were cut from |

Multi-angle: projects/motion_check/output/multiangle/ (report.md, runs/*.json.gz, solid_orbit/).
Mobile safe areas: output/safe_area/ (cafe_before: old build, subtitles under the UI; cafe_after: platform-safe
build + device_preview.png; motion_check).

Notes: seated feet are not foot-locked (they follow the seated swivel, Omar f146-150 up to 11 cm/frame); the
flicker window excludes characters by design (environment shimmer, not the turn).
| orbit_contact_sheet.png (output/multiangle) | diagnostic orbit (occluders hidden), 12 angles |
