# 🖼️ Lidando com Dados Binários em Arquivo com Python

![Banner](https://img.shields.io/badge/Python-3.8.1-blue?logo=python&logoColor=white)  
![Status](https://img.shields.io/badge/Projeto-Exemplo%20Educativo-brightgreen)  
![Binary](https://img.shields.io/badge/Tipo-Dados%20Binários-lightgrey)  

---

## 📖 Introdução

Lidar com **arquivos binários** em Python é uma habilidade prática essencial para trabalhar com dados complexos e formatos personalizados.  

Arquivos binários são usados para armazenar informações de forma compacta e eficiente, como **imagens, vídeos, áudios e executáveis**.  

Essa habilidade é imprescindível em áreas como:  
- 🖼️ Processamento de imagem  
- ⚙️ Engenharia de software embarcado  
- 🎮 Desenvolvimento de jogos  

Além disso, manipular dados binários pode trazer ganhos de **desempenho**, já que trabalhar com bytes é mais rápido do que processar dados em formato texto.  

---

## 🎯 Situação-Problema

Uma empresa de design gráfico precisava de uma ferramenta capaz de:  
- Visualizar imagens  
- Manipular dados binários dessas imagens  
- Criar cópias e aplicar efeitos criativos  

O gerente solicitou um programa em Python para atender essa necessidade.  

---

## 🚀 Objetivos do Programa

O programa deve:  
1. Carregar uma imagem do sistema de arquivos.  
2. Converter a imagem em dados binários.  
3. Exibir esses dados.  
4. Salvar os dados em um arquivo binário.  
5. Criar uma cópia do arquivo binário.  
6. Manipular os bytes (ex.: inverter ou adicionar ruído).  
7. Recarregar a imagem manipulada e exibi-la.  

---

## 💻 Código em Python (3.8.1)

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

    # Criar uma cópia do arquivo binário
    with open("original_img.bin", "rb") as original_file:
        data = original_file.read()

    with open("copy_img.bin", "wb") as copy_file:
        copy_file.write(data)

    # Manipular os dados do arquivo binário cópia (inverter bytes)
    with open("copy_img.bin", "rb") as copy_file:
        data = bytearray(copy_file.read())

    data = data[::-1]  # Inversão simples de bytes

    with open("copy_img.bin", "wb") as copy_file:
        copy_file.write(data)

    # Carregar e mostrar a imagem modificada
    modified_data = np.frombuffer(data, dtype=np.uint8).reshape(img_data.shape)
    modified_img = Image.fromarray(modified_data)
    modified_img.show()

if __name__ == "__main__":
    main()

📝 Passo a Passo Explicado

Carregar a imagem original

Image.open("simple_icon.png") abre a imagem.

img.show() exibe a imagem para visualização inicial.

Converter a imagem em dados binários

np.array(img) transforma a imagem em um array NumPy.

.tobytes() converte o array em sequência binária.

Salvar em um arquivo binário

Arquivo original_img.bin criado no modo wb.

Dados gravados com file.write().

Copiar o arquivo binário

Leitura com rb e escrita em copy_img.bin.

Manipular os dados

Conversão para bytearray para modificar bytes.

Exemplo: data[::-1] → inverte todos os bytes.

Carregar e exibir a imagem modificada

np.frombuffer() reconstrói o array com os bytes.

Image.fromarray() gera a imagem novamente.

modified_img.show() exibe o resultado.

📌 Pontos Importantes

wb / rb → abrem arquivos no modo binário.

.tobytes() → converte arrays NumPy em bytes.

bytearray → permite manipular os bytes diretamente.

Mostra como pequenas alterações nos dados binários impactam no conteúdo visual de uma imagem.
