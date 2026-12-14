4. Chain-of-Thought Prompting: Series Circuit
Prompt:

Use Ohm's Law to find current in a series circuit. Output only these 4 bullets:
- Known values
- Equivalent resistance Req = R1+R2+… (show the sum)
- Compute I = V/Req (show numbers)
- Final answer with units (round to 2 decimals).
Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
Response:

Known values: V = 24 V, R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
Req = 3 + 5 + 4 = 12 Ω
I = 24 / 12
I = 2.00 A
Final question (same format): V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?

Response:Known values: V = 18 V, R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
Req = 2 + 2 + 1 + 3 = 8 Ω
I = 18 / 8
I = 2.25 A

Observation: Breaking the task into steps forces the correct series sum first and then I = V/Req. This reduces mistakes and makes each step easy to check.
