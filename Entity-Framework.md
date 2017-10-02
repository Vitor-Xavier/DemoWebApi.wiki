## Entity Framework (SQL Server)

O Entity Framework é uma ferramenta de mapeamento objeto relacional, que elimina a necessidade de se trabalhar com código SQL, pois no Entity os dados são manipulados através de classes mapeadas com tabelas do banco de dados, onde a tradução é totalmente realizada pelo Entity, embora seja possível enviar comandos SQL diretamente.

### Instalação

Para utilizar os recursos do Entity Framework é necessário adicionar o pacote Nuget [Entity Framework](https://www.nuget.org/packages/entityframework/) que pode ser feito tanto pelo Package Manager do Nuget pelo comando 'Install-Package EntityFramework', quanto por sua interface visual procurando por Entity Framework e o instalando.

### Configuração

Após instalar o pacote é necessário adicionar uma conexão de dados para que o Entity possa visualizar o banco de dados e realizar suas operações, assim no arquivo Web.config adicione uma connection string conforme trecho de código a seguir, e insira o providerName para o banco utilizado e indique ao final da connectionString que o EntityFramework utilizará essa conexão 'MultipleActiveResultSets=True;App=EntityFramework', neste exemplo será utilizado o padrão Code First e o banco de dados SQL Server, porém existem demais técnicas para se trabalhar com este framework, tutorial sobre esse padrão e convenções disponíveis em [Code First](https://msdn.microsoft.com/pt-br/library/hh972463.aspx).

```
<configuration>
...
<connectionStrings>
    <add name="LOCALDB" connectionString="Data Source=.\SQLEXPRESS;Initial Catalog=BDTESTEAPI;User ID=sa;Password=123456;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
  </connectionStrings>
...
</configuration>
```

### Contexto e entidades

Feito isso só é necessário definir o contexto do banco de dados e as classes de entidade que o Entity utilizará no mapeamento, uma classe de entidade é uma classe comum de modelo, porém é aconselhável utilizar alguns padrões de nomenclatura definidos pelo Entity, que podem ser encontrados em [Entity Framework Code First](https://msdn.microsoft.com/pt-br/library/hh972463.aspx​) ou mesmo adicionar Data Annotations para especificar as propriedades.

```C#
    [Table("tb_teste")]
    public class Teste
    {
        [Key]
        public int TesteId { get; set; }

        [Column("nome_teste")]
        public string Nome { get; set; }
```

Sobre a contexto do banco é considerado boa prática adicionar uma pasta 'Context' para comportar a classe de contexto, que deve herdar de DbContext e em seu contrutor chamar o construtor da classe base passado como parâmetro o nome da connection string definida no Web.config, exemplo base(" name = LOCALDB "), e na classe definir quais classes devem ser mapeadas com o DbSet.
```
using System.Data.Entity;
using TesteOAuth.Models;

namespace TesteOAuth.Context
{
    public class DatabaseContext : DbContext
    {
        public DatabaseContext() : base(" name = LOCALDB ") { }

        public virtual DbSet<Categoria> Categorias { get; set; }
        public virtual DbSet<Teste> Testes { get; set; }
    }
}
```
