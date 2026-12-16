# Angular Project Demo

A student and department management app built with Angular 15 and Bootstrap in 2023, while I was learning Angular. It covers routing, nested routes, services and forms.

## Pages

- `/home`, `/aboutus` and `/contactus` are static pages.
- `/student` lists students and shows the details of one of them. The list lives in the component and does not call a back end.
- `/department` lists departments, with the child routes `/department/details/:id` and `/department/add`.
- Any other URL shows a not-found page.

The department pages call an API at `https://localhost:7196/api/department/` through `DepartmentService`. That back end is not part of this repository.

## Running it

```bash
npm install
npm start
```

Then open http://localhost:4200. The department pages need the back end above; the rest of the app works without it.
