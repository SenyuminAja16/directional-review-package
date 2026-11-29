# Multi-angle preflight: motion_check

13 diagnostic builds, 292 s, 0 frames rendered.

| camera | preflight | FAIL checks | WARN checks | elevation |
|---|---|---|---|---|
| az000 | FAIL | joint_speed, turn_pop | face_feature_jump, foot_mismatch, foot_sliding, foot_sliding_screen, joint_accel, joint_speed, proportions, rise_phase, sprite_pop, turn_edge_on, turn_pop, view_unsupported | [2.2, 3.2] |
| az045 | FAIL | joint_speed | face_feature_jump, foot_mismatch, foot_sliding, foot_sliding_screen, joint_accel, proportions, rise_phase, scissor_walk, turn_edge_on, view_unsupported | [2.3, 3.0] |
| az090 | FAIL | foot_sliding, limb_pop | joint_accel, joint_speed, proportions, sprite_pop, turn_edge_on, turn_pop, view_unsupported | [2.1, 3.0] |
| az135 | FAIL | foot_sliding | face_feature_jump, foot_sliding_screen, joint_speed, proportions, sprite_pop, turn_edge_on, turn_foot_drift, view_unsupported | [2.1, 3.0] |
| az180 | FAIL | foot_sliding | face_feature_jump, joint_accel, joint_speed, proportions, sprite_pop, turn_edge_on, turn_foot_drift, view_unsupported | [2.1, 3.1] |
| az225 | FAIL | foot_sliding | face_feature_jump, foot_mismatch, foot_sliding, foot_sliding_screen, joint_accel, joint_speed, proportions, sprite_pop, turn_edge_on, view_unsupported | [2.2, 2.9] |
| az270 | FAIL | foot_sliding, limb_pop | face_feature_jump, foot_mismatch, foot_sliding, joint_accel, joint_speed, proportions, turn_edge_on | [2.3, 3.1] |
| az315 | FAIL | foot_sliding, joint_speed | arm_swing, face_feature_jump, foot_mismatch, foot_sliding, foot_sliding_screen, joint_accel, joint_speed, proportions, turn_edge_on, view_unsupported | [2.2, 3.3] |
| high40_az270 | FAIL | limb_pop | camera_elevation, face_feature_jump, foot_sliding, joint_accel, joint_speed, proportions, turn_edge_on | [38.4, 41.0] |
| low_az270 | FAIL | foot_mismatch, foot_sliding, limb_pop | face_feature_jump, foot_mismatch, foot_sliding, joint_accel, joint_speed, proportions, turn_edge_on | [-11.2, -9.7] |
| orbit | FAIL | foot_sliding, joint_speed, limb_discontinuity, limb_pop, turn_pop | face_feature_jump, foot_sliding_screen, joint_accel, joint_speed, proportions, scissor_walk, sprite_pop, turn_edge_on, turn_foot_drift, turn_pop, view_unsupported | [3.9, 5.5] |
| dolly_az300 | FAIL | foot_sliding | face_feature_jump, foot_mismatch, foot_sliding, foot_sliding_screen, joint_accel, joint_speed, proportions, turn_edge_on | [2.7, 4.5] |
| ots_sam | FAIL | foot_sliding | face_feature_jump, foot_sliding_screen, joint_accel, joint_speed, proportions, sprite_pop, turn_edge_on, turn_foot_drift, view_unsupported | [4.5, 23.0] |

## Camera invariance

```
{
 "heading_max_deg": 0.0,
 "root_max_m": 0.0,
 "prop_max_m": 0.0,
 "foot_max_m": 0.7034,
 "where": {
  "foot": [
   "omar",
   23,
   "low_az270"
  ]
 }
}
```

## Unsupported / approximate

- camera elevation [38.4, 41.0] deg: high40_az270
- rear_3q -> back: az000, az045, az090, az135, az180, az225, orbit, ots_sam
- rear_3q -> s: az000, az090, az135, az180, az315, orbit, ots_sam
- side -> q: az000, az045, az180, az225, az270, az315, dolly_az300, high40_az270, low_az270, orbit, ots_sam
