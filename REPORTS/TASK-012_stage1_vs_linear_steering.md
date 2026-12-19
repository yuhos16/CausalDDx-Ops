# TASK-012 · Match the realized visual perturbation on training cases

## Match the realized visual perturbation on training cases · 2026-12-19T05:08:53Z

The global linear control adds the same vector to every projected visual token. Its direction is the unit vector from the average negative training representation to the average positive one. Each image contributes its mean token vector once. Check all 341 paired Derm7pt and 1,968 SkinCon training IDs against the locked training corpus. Seven checklist and 38 seen SkinCon findings use the full explicit annotations on those training IDs, matching the original editor.

For each of the ten held-out names, use the difference of two soft training prototypes. The weights come from the same frozen gallery scores and temperature as the spatial editor, without any held-out annotations. Only the locked spatial editor additionally projects away seen training scores. Any difference in transfer consequently includes the choice of direction as well as the spatial parameterization.

For each concept, measure the squared norm of the actual spatial edit per visual token, after both BF16 casts. Average tokens within each image first, then weight each training image and both directions equally. Set the linear amplitude to the square root of that estimate. Measure the remaining training mismatch after BF16 casting. No operating point uses a test decision or an independent probe coefficient. Both signs and the cyclic control are computed before selecting the sign opposite to each test annotation.

Training SHA-256 eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea. Source corpus SHA-256 0425d010d1a4873460a70d5ae218e28ec618e7d07bf934dfbb256e553233a70c. Design SHA-256 d1c6fc43761dae221e8e99a4e1a6545c9bed661f3e2f543bb2732dd7e2647ee3. Source revision 260d711bad46a20705230def7b30e4047079341b.
