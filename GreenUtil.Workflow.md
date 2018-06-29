## `Automata<T>`

Classe para representar um automato
```csharp
public class GreenUtil.Workflow.Automata<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddTransition(`String[]` previousStates, `String[]` nextStates, `IValidator<T>` validator) | Adiciona transições com base em um conjunto de status de origem e um conjunto de status de destino | 
| `void` | AddTransition(`String` previousState, `String` nextState, `IValidator<T>` validator) | Adiciona transições com base em um conjunto de status de origem e um conjunto de status de destino | 
| `Boolean` | Evaluate(`T` container, `String` previousState, `String` nextState, `String&` message) | Avalia se uma transição é valida ou não | 


## `IValidator<T>`

Interface para a regra de validação
```csharp
public interface GreenUtil.Workflow.IValidator<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Validate(`T` container, `String&` message) |  | 


