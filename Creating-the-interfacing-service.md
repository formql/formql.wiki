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
In order to let FormQL use the service, the app needs to 
1. Define the Service in 'NgModule' making sure to link the service with the string `'FormQLService'`
```typescript
@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    FormQLModule,
    FormQLEditorModule,
  ],
  providers: [MyAppService, {provide: 'FormQLService', useClass: MyAppService }],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
2. Create the service implementing the `IFormQLService` interface


