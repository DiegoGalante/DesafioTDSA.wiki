![AtualizarMedicoViewModel](https://drive.google.com/uc?export=view&id=1YnNJvk4qBXNLCfWrtifRxMfW4EkW7lAe)

Os dados do schema consiste em:
Id: Guid
Nome : string
Cpf: string
Crm : string
Especialidades : ["string"]

Todos são obrigatórios até mesmo a especialidade onde é necessário pelo menos um item na lista. O nome não pode exceder 255 caracteres.
Seguem a mesma obrigatoriedade do cadastrar.
Única diferença é que o Id deve ser informado!

São representados no sistema pela viewModel
```c#
public class AtualizarMedicoViewModel
{
    [Required(ErrorMessage ="Campo Id é requerido para a atualização!")]
    public Guid Id { get; set; }
    public string Nome { get; set; }
    public string Cpf { get; set; }
    public string Crm { get; set; }
    public List<string> Especialidades { get; set; }
}
``` 

# Validação 
A validação segue o mesmo padrão do cadastrar pois mapeia e valida o mesmo objeto:
```c#
public MedicoValidation()
{
    RuleFor(c => c.Id)
        .NotEmpty().WithMessage("{PropertyName} do Médico não informado");

    RuleFor(x => x.Nome)
        .NotNull()
        .NotEmpty()
        .WithMessage("{PropertyName} é obrigatório!")
        .MaximumLength(255)
        .WithMessage("{PropertyName} não pode ser maior que 255 caracteres!");

    RuleFor(x => x.CRM)
        .NotEmpty()
        .NotEmpty()
        .WithMessage("{PropertyName} é obrigatório!");

     RuleFor(x => x.Especialidades)
         .Must(ValidaQuantidadeMinimaDeEspecialidades)
         .WithMessage("{PropertyName} deve ter no mínimo uma especialidade!");

     RuleFor(x=>x.CPF)
         .Must(CpfValidacao.Validar)
         .WithMessage("{PropertyName} inválido!");
}

private bool ValidaQuantidadeMinimaDeEspecialidades(List<Especialidade> especialidades)
{
    if (especialidades == null)
        return false;
	
    if (!especialidades.Any())
        return false;

	return true;
}
``` 

* Os {PropertyName} indicam o nome da propriedade em si, dessa forma não precisando copiar de forma manual.

# Utilização da validação
```c#
public void ValidarMedico(Medico medico)
{
    var result = new MedicoValidation().Validate(medico);
    if (!result.IsValid)
       _notificacador.NotificarErros(result);
}

public void MetodoExemplo(Medico medico)
{
   ...
   ValidarMedico(medico);
   ...
}
```
* Para saber mais do Notificador veja nesta página.