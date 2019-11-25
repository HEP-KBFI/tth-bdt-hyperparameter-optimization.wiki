# Particle swarm optimization (PSO)

<img src="https://esa.github.io/pagmo2/_images/pso.png" height="250" width="500">
<p>
<img src="http://pubs.sciepub.com/jit/2/1/3/image/fig5.png" height="250" width="400">
</p>

Calculating the speed for next iteration:

*V<sub>{t+1}</sub> = w <span>&#215;</span> V<sub>t</sub> + c<sub>1</sub> <span>&#215;</span> r<sub>1</sub> <span>&#215;</span> (P<sub>t</sub> - X<sub>t</sub>) + c<sub>2</sub> <span>&#215;</span> r<sub>2</sub> <span>&#215;</span> (G<sub>t</sub> - X<sub>t</sub>)*

*c<sub>1</sub> = c<sub>2</sub>* for balancing exploration and exploitation

Calculating the position for the next iteration:

*V<sub>{t+1}</sub> = X<sub>t</sub> + V<sub>t</sub>*

