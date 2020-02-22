# Terceira parte Render Baseado em Física
## Alunos: Gustavo Menezes Henriques e Ítalo Nicácio dos Santos de Gomes Figueiredo
### 1.Introdução

Esse trabalho tem como intuito implementar a câmera pinhole(em uma posição arbitrária), e um carregador de malhas 3D para o renderizador que está sendo desenvolvido durante a disciplina de render baseado em física.

### 2.Desenvolvimento

Para a implementação foi usado como base a câmera ortográfica que já havia sido implementado pelo professor, fazendo alterações para se adaptar a uma câmera do tipo pinhole.

**-Alterações:**

**.Os raios lançados partem de um mesmo ponto de origem(Diferente da ortográfica)**

![](https://i.postimg.cc/MHXKLTjh/camera.png)

Figura 1 - Raios saindo do mesmo ponto

**.Distância entre o ponto focal e a tela**

![](https://i.postimg.cc/bNhqb3m7/camera1.png)

Figura 2 - Distância entre a tela e o foco

**.Exemplo com esferas**

![](https://i.postimg.cc/DZTXRq2R/imagens-render.jpg)

Figura 3 - Câmera perspectiva 

Depois da implementação da câmera perspectiva, tornou-se necessário o carregamento de objetos mais concreto que apensas esferas e triângulos, sendo assim, foi implementado com a ajuda da biblioteca assimp, onde será possível carregar um arquivo .obj(vindo do blender por exemplo), que nada mais é que uma lista com vários triângulos(que já conseguimos renderizar).

**.Reultado com carregador de malhas:**

![](https://i.postimg.cc/xdYj2gzG/Whats-App-Image-2020-02-21-at-14-11-46.jpg)

Figura 4 - Malha carregada com o atributo de cor

### 3.Conclusão

Foi colocado em prática a parte teórica vista em sala sobre o modelo matemático de uma câmera perspectiva resultando em um excelente aprendizado, junto com uma funcionalidade importante para o render que é o carregador de malhas 3D.

### 4.Referências
.Slides aulas
