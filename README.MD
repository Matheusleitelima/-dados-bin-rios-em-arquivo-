# 🖼️ Manipulação de Arquivos Binários com Imagens em Python

Este projeto demonstra como **manipular arquivos binários usando imagens** com Python, utilizando as bibliotecas **Pillow (PIL)** e **NumPy**.

---

## 📂 Conceito

Arquivos binários armazenam dados em formato de **bytes**, permitindo:  
- Armazenar imagens, vídeos, áudios, PDFs, etc.
- Realizar manipulações de baixo nível nos dados.
- Otimizar desempenho em comparação ao processamento de texto.

No exemplo abaixo, uma imagem é carregada, convertida para binário, copiada, manipulada (inversão dos bytes) e recriada para visualização.

---

## 💻 Código Python (3.8.1)

```python
from PIL import Image
import numpy as np
 
def main():
    # Carregar a imagem original
    img = Image.open("simple_icon.png")
    img.show()
 
    # Converter a imagem em dados binários
    img_data = np.array(img)
    binary_data = img_data.tobytes()
 
    # Salvar os dados binários em um arquivo
    with open("original_img.bin", "wb") as file:
        file.write(binary_data)
 
    # Copiar o arquivo binário
    with open("original_img.bin", "rb") as original_file:
        data = original_file.read()
    
    with open("copy_img.bin", "wb") as copy_file:
        copy_file.write(data)
 
    # Manipulação dos dados do arquivo binário cópia
    # Exemplo: Inverter os bytes
    with open("copy_img.bin", "rb") as file:
        data = bytearray(file.read())
    
    # Inverte todos os bytes
    data = data[::-1]
 
    with open("copy_img.bin", "wb") as file:
        file.write(data)
 
    # Carregar e mostrar a imagem manipulada
    modified_data = np.frombuffer(data, dtype=np.uint8).reshape(img_data.shape)
    modified_img = Image.fromarray(modified_data)
    modified_img.show()
 
if __name__ == "__main__":
    main()
```

---

## 📝 Explicação Passo a Passo

1. **Carregar a imagem** → abre `simple_icon.png` e exibe (`img.show()`).  
2. **Converter em binário** → `np.array(img)` transforma a imagem em array NumPy, e `tobytes()` converte para bytes.  
3. **Salvar em arquivo binário** → cria `original_img.bin` com os bytes da imagem.  
4. **Copiar o arquivo** → gera `copy_img.bin`.  
5. **Manipulação dos dados** → inverte os bytes (`[::-1]`) para mostrar como a alteração de binário impacta a imagem.  
6. **Reconstruir imagem** → `np.frombuffer` e `Image.fromarray` recriam a imagem a partir dos bytes modificados.  
7. **Exibir imagem manipulada** → `modified_img.show()` mostra o resultado final.

⚠️ Observação: A inversão dos bytes geralmente **corrompe visualmente a imagem**, mas serve para entender o funcionamento de arquivos binários.

---

## 📌 Pontos Importantes

- Arquivos binários usam `"wb"` / `"rb"` para escrita e leitura.  
- `tobytes()` → converte arrays em bytes.  
- `bytearray` → permite manipular bytes diretamente.  
- Alterações em arquivos binários podem modificar completamente o conteúdo original.
