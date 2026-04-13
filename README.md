# Iluminação de Phong com OpenGL

Implementação do modelo de iluminação de Phong em C++ com OpenGL 3.3 e GLSL,
desenvolvida como projeto acadêmico na UNIFEI.

## Sobre o projeto

O modelo de Phong decompõe a iluminação em três componentes:

- **Ambiente (ambient)** – luz base que atinge o objeto independente da fonte
- **Difusa (diffuse)** – luz que varia conforme o ângulo entre a normal e a fonte de luz
- **Especular (specular)** – reflexo brilhante dependente da posição da câmera
- **Final (phong)** – combinação dos três componentes acima

O projeto `final` adiciona animação com colisão de bordas, rotação e mudança
dinâmica de cor de fundo.

## Tecnologias

- C++
- OpenGL 3.3 / GLEW
- GLSL (vertex e fragment shaders)
- GLM (matemática matricial)
- FreeGLUT

## Como executar

1. Clone o repositório:
```bash
   git clone https://github.com/LaraAlves22/Cubo_3D-Computa-o_Visual.git
```
2. Compile com o Makefile:
```bash
   make
```
3. Execute um dos programas:
```bash
   ./phong
   ./final
```

## Controles (`final`)

| Tecla | Ação |
|-------|------|
| `a` | Aumenta o tamanho do cubo |
| `d` | Diminui o tamanho do cubo |
| `q` / `ESC` | Sai |
