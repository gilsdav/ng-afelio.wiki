To generate mock system into your project you have to use `mocks` command:

`ng-afelio mocks`

It will:
* Add an example of configuration into the `environment.ts`
  ```js
  mock: {
    enable: true, // enable mocking system (put false for production)
    all: false, // enable all mocks
    services: {
      getPets: true // enable a specific mock
    }
  }
  ```
* Create a "mocks" folder into your
  * `mockHttpInterceptor.ts`: mocking mechanism *(modify at your own risk)*
  * `*.mock.ts`: one of you mocks file
    ```ts
    export interface Mock {
        url: string | RegExp;
        methods: string; // GET, POST, PUT, DELETE
        name: string; // reference to "environment.ts" name (example: "getPets")
        response: (request: HttpRequest<any>, matches?: string[]) => Observable<HttpResponse<any>> | HttpResponse<any>;
        delay?: number;
        checkQueryParams?: boolean;
    }

    ```
  * `mocks.ts`: index that refers your mocks files

You finally have to add `...(environment.mock.enable ? [mockInterceptorProvider] : [])` into your `app.module.ts`.