```fsharp
open System
open WebAnchor.RequestFactory
open System.Threading.Tasks


type Planet = {
    Name:string; 
}

type IMyApi = 
    [<HttpAttributes.Get("planets/{id}")>]
    abstract Get : id:int -> Task<Planet> 

 
[<EntryPoint>]
let main argv = 
  let download = async {
    let api = WebAnchor.Api.For<IMyApi>("http://swapi.co/api/")
    let! result = Async.AwaitTask(api.Get 1)
    return result
  }

  let finalResult = Async.RunSynchronously download
  printfn "Task result is : %O" finalResult.Name
   
  Console.ReadLine() |> ignore
  0
```