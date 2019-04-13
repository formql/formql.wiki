## Interfacing Service
Any application that intends to use FormQL needs to implement a service that follows the `IFormQLService` signature (in the package [@formql/core](https://www.npmjs.com/package/@formql/core)), this allows FormQL to interact with the form and data and gives the flexibility to use any backend technology.

### IFormQLService
```typescript
export interface IFormQLService {
    getData(dataSource: FormDataSource, ids: Array<string>): Observable<any>;
    saveData(dataSource: FormDataSource, ids: Array<string>, data: any): Observable<any>;
    getForm(name: string): Observable<any>;
    getForms(): Observable<any>;
    saveForm(name: string, form: FormWindow): Observable<any>;
}
```