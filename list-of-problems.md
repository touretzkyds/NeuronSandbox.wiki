Peanut Butter and Jelly (AND function): edit the threshold from 0 to 1.5

Peanut Butter and Jelly (AND function): edit the threshold from -1 to 1.5

Wear my boots (OR function): edit the threshold from 1 to 0.5 (threshold has to come down instead of up)

Peanut Butter and Jelly (AND function): edit w1 from 0 to 1 where threshold is 1.5

Peanut Butter and Jelly (AND function): edit w1 and w2 from 1 to 2 where threshold is 3.5 (scaling weights based on threshold)

Can I go to the swimming pool, summer and **not** raining (A and NOT B): edit w2 from 1 to -1, where w1 = 1 and threshold = 0

Not Peanut Butter and Not Jelly (NOT A and NOT B): edit threshold from 1 to -1, where w1 = -1, w2 = -1

Will we have indoor recess today (raining OR snowing)? (OR function): edit the threshold from 1 to 0.5

Can I go on the class field trip (permission slip AND NOT misbehaved)? (A and NOT B): edit threshold from 1 to 0, where w1 = 1, w2 = -1

Should I play outside? (need exercise OR is sunny) (OR function): edit weight w1 = -1 to 1, where threshold = 0, w2 = 1

Peanut Butter and Jelly (AND function) : edit threshold = 1 to 2, where w1 = 2, w2 = 2 (scaled up AND)

Should I play outside? (need exercise OR is sunny) (OR function): edit w1, w2 = 1 to 2.5, where threshold = 2 (scaled up OR)

Will Bob miss the bus? (overslept, today is sunny) (we only care about A): edit w2 = 1 to 0, threshold = 0, w1 = 1

Will Bob miss the bus? (woke up on time, today is sunny) (NOT A): edit w1 and threshold from 0 to -1, w2 = 0

**3+ INPUTS**

Can I go on the amusement park ride, have ticket, NOT carrying drink, and tall enough (A and NOT B and C): edit threshold to 0, w1 = 1, w2 = -2, w3 = 1

Can I go on the amusement park ride, have ticket, NOT carrying drink, and tall enough (A and NOT B and C): edit w2 to -2, w1 = 1, w2 = 1, w3 = 1, threshold = 0

Will I pass this test? (Majority need to be true: enough sleep, studied, enjoy class): edit threshold from 0 to 1, w1 =w2 = w3 = 1

***

Problems where threshold is negative

Problems where weights aren't uniform

Problems with mixed positive and negative weights

Tricky cases: output always 1; alllow change to weights and threshold

Tricky cases: output always 0; allow change to weights and threshold

Problems where an input must be false (requires negative weight)