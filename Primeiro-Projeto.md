# Visual Studio

Antes de tudo, é altamente recomendado instalar o **Visual Studio**, que será o ambiente de desenvolvimento utilizado a partir desse ponto nos tutoriais. Você pode baixar a verão express gratuitamente [aqui](https://www.visualstudio.com/downloads/).

O Visual Studio é uma IDE(_integrated development environment_), ou seja, é um programa com ferramentas integradas para auxiliar a programação. É o equivalente ao Code::Blocks e ao Borland para C#, só que **muito** melhor.

Após a instalação, quando se abre o Visual Studio têm-se a seguinte tela:
![](https://github.com/ITAbits/treinamento-csharp/blob/master/img/vshome.png)

Para a criação do programa, é necessário primeiramente se criar um projeto (que é basicamente a forma do Visual Studio de facilitar a integração de varios arquivos em um programa só). Vá em **File->New->Project...** Será aberta uma janela como a seguinte:
![](https://github.com/ITAbits/treinamento-csharp/blob/master/img/vsnewproject.png)

Escolha **Console Application** e dê um nome para o projeto (foi colocado _HelloWorld_). Então clique em **OK**.

O Visual Studio vai gerar uma estrutura de arquivos com um **Program.cs** já aberto (esse arquivo é o arquivo onde a **main** é implementada).

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}
```

É perceptivel que a sintaxe é bem parecida com a de C. Apesar da função _Main_ estar dentro de um pouco mais de outras coisas que a de C, ainda é facil de entender que o que estiver escrito ali é o que vai ser executado quando o codigo for executado. Em C# **funções** são chamadas de **métodos**, e a partir de agora ambas as palavras serão usadas com o mesmo significado.
