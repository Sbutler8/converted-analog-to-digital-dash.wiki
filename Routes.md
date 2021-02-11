## I plan to implement the following routes in my application

### FrontEnd
1. `/login` --> login page with demo user and signup(modal) button to create account
2. `/cars` --> Once the user is logged in they select which car they are driving, or create new car(modal) button
   * add new car modal form has fields:
      * name
      * year
      * make
      * model
      * vin
      * mileage
      * picture
3. `/cars/<int:carId>/dash` --> goes to next page to show SVG dash layout options you want. Button to look up codes (form modal to input vin or year, make, model).
4. `/cars/<int:carId>/dash/<int:dashId>` -->  displays dash with all gauges
5. `/map` --> Shows map SVG dash component in order to get directions

### Backend
1. `api/users`
2. `api/users/<int:id>` ['GET', 'POST']
   * ['GET']: query for all cars based on user and return Year, Make, Model, and Picture
   * ['POST']: create new car based on user with name year, make, model, vin(optional), picture(optional)
3. `api/map/<string:map_bookmark>`
4. `api/obd/<string:code>`
5. `/diag?vin=<vin>&mileage=<mileage>&dtc=<dtc>`
   * reference [documentation](https://api.carmd.com/member/docs#diagnostics)
