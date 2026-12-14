3. One-Shot and Few-Shot Prompting: Resistance Calculation
One-shot prompt:

Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.
Now, calculate the resistance if the voltage is 12 V and the current is 3 A.
Response: Resistance = V/I = 12/3 = 4 Ω.

Few-shot prompt:

Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.
Now, calculate the resistance if the voltage is 18 V and the current is 6 A.

Response: Voltage = 18 V, Current = 6 A → Resistance = 18/6 = 3 Ω.

Observation:One-shot: the AI picked up the pattern (R = V/I) from a single example.
Few-shot: the AI copied the exact answer format (Voltage → Resistance = V/I = … Ω) more consistently.
Caveat: all three examples gave 5 Ω, which could bias a weaker model toward answering "5 Ω". Varied examples make better few-shot prompts.
