Original:

* q(t) = p(t) + G * D(t-1)
* D(t) = G*D(t-1) - Eta * grad(q(t))
* p(t+1) = p(t) + D(t)

In terms of q instead of p:

* D(t) = G * D(t-1) - Eta * grad(q(t))
* q(t+1) = q(t) + D(t) + G*(D(t) - D(t-1))

