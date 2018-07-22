By default, when the Request model, controller, and views are scaffolded, in the form view where a user can create a new maintenance request, the ```requestDateTime``` field allows the user to pick the date and time of the request. The ```form.html.erb``` file has the following:
```
<div class="field">
    <%= form.label :requestDateTime %>
    <%= form.datetime_select :requestDateTime%>
</div>
```
The create view for a new maintenance request looks like:[View Screenshot](https://drive.google.com/file/d/1aJKngWXgIW-XYEHWj4siBbQwdvfJ-PE8/view?usp=sharing)

We don't want the datetime selector to be present in the form to create a new maintenance request because we don't want a tenant to pick a date and time for when they are submitting the form. When the tenant clicks Create Request, we want the date and time the request is submitted to be automatically set. To do that, change the ```form.html.erb``` file to the following:
```
<div class="field">
  <%= form.hidden_field :requestDateTime, value: Time.now %> 
</div> 
```

The field is now hidden in the form, so a tenant does not see it as an option for them to select a date and time for when they are making the maintenance request. Instead, we set the value of of the ```requestDateTime``` field to the current time with ```Time.now```.

