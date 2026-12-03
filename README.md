Lagrangian coordinate: position $x$, velocity $v(x,t)$

Eulerian coordinate: position $\eta(x,t)$, velocity $u(\eta(x,t),t)=v(x,t)$

Equation:
\[
\begin{cases}\partial_t\eta(x,t)=v(x,t)\\\eta(x,0)=\eta_0(x)\end{cases}
\]
The Eulerian domain：$\Omega(t)$, the Lagrangian domain: $\Omega(0)$. $\eta$ is the change of coordinates: $x \rightarrow \eta(x,t)$

In Eulerian domain, the flat metric is $\delta_{ij}$, then induce a metric $g_{ab}$ in Lagrangian domain:
\[
g_{ab}=\delta_{ij}\frac{\partial \eta_i}{\partial x_a}\frac{\partial \eta_j}{\partial x_b},\,\,g=F^TF,\,\,g^{-1}=F^{-1}F^{-T}
\]
[[Covariant Differentiation]] in Lagrangian domain: 
Christoffel symbols $\Gamma^c_{ab}$:
$$\begin{aligned}
\Gamma^c_{ab}=&\frac{g^{cd}}{2}\left(\frac{\partial g_{bd}}{\partial x_a}+\frac{\partial g_{ad}}{\partial x_b}-\frac{\partial g_{ab}}{\partial x_d}\right)\\=&\frac{1}{2}(F^{-1}F^{-T})_{cd}\left(\partial_a (F^TF)_{bd}+\partial_b(F^TF)_{ad}-\partial_d(F^TF)_{ab}\right)
\\=&F^{-1}_{ci}\partial_a F_{ib}=\partial_{\eta_i}x_c\frac{\partial^2 \eta_i}{\partial x_a\partial x_b}.
\end{aligned}$$
The $(0,r)$ tensor change formula between the coordinates
$$k_{a_1\cdots a_r}=F_{i_1a_1}F_{i_2a_2}\cdots F_{i_ra_r}w_{i_1\cdots i_r}$$
Then 
Eulerian coordinate: $(0,1)$-tensor $u_a$ (vector), $(1,0)$-tensor $u^a=\delta^{ab}u_b$          
Lagrangian coordinate: $(0,1)$-tensor $v=F^Tu$, $(1,0)$-tensor $v^a=g^{ab}v_b$
Eulerian coordinate: $(0,2)$-tensor 
$$T_{ba}=\nabla_{\eta_a} u_b=\partial_{\eta_a} u_b$$
Lagrangian coordinate: $(0,2)$-tensor $$V_{ba}=\nabla_a v_b=\partial_a v_b-\Gamma^c_{ab}v_c=\partial_a v_b-F^{-1}_{ci}\partial_a F_{ib} v_c$$The relation between $\nabla_a v_b$ and $\nabla_{\eta_a}u_b$:
$$\nabla_av_b=\frac{\partial\eta_\alpha}{\partial{x_a}}\frac{\partial\eta_{\beta}}{\partial x_b}\nabla_{\eta_\alpha}u_\beta$$
Since $[\nabla_{\eta_a},\nabla_{\eta_b}]=0$, then $[\nabla_a,\nabla_b]=0$
Eulerian coordinate: $(1,1)$-tensor 
$$T^c_a=\delta^{cb}\nabla_{\eta_a} u_b=\delta^{cb}\partial_{\eta_a} u_b$$
Lagrangian coordinate: $(1,1)$-tensor $$V_a^c=g^{cb}\nabla_a v_b=\nabla_a(g^{cb}v_b)=\nabla_a v^c=\partial_a v^c+\Gamma^c_{da}v^d$$The orthogonal of $(r,s)$ tensor $S$ to the boundary is given by $$(\Pi S)^{b_1\cdots b_r}_{a_1\cdots a_s}=\gamma^{b_1}_{c_1}\cdots\gamma^{b_r}_{c_r}\gamma^{d_1}_{a_1}\cdots\gamma^{d_s}_{a_s}S^{c_1\cdots c_r}_{d_1\cdots d_s}$$where $\gamma_{ij}=g_{ij}-N_iN_j$, $\gamma^{i}_j=g^{ik}\gamma_{kj}=\delta^{i}_{j}-N_jN^i$, $\gamma^{ij}=g^{ik}\gamma^j_k=g^{ij}-N^iN^j$
Eulerian:$$(\Pi\nabla)_a=\gamma^b_a\nabla_b,\,\, (\Pi\nabla^r)_{a_1\cdots a_r}=\gamma_{a_1}^{c_1}\cdots\gamma_{a_r}^{c_r}\nabla_{c_1}\cdots\nabla_{c_r}$$
$$[(\Pi\nabla)_a,(\Pi\nabla)_b]f=\gamma_a^d\nabla_d(\gamma_b^c\nabla_cf)-\gamma_b^c\nabla_c(\gamma_a^d\nabla_df)$$
