# How to set the date and time of the maintenance request to the current date and time?

By default, when the Request model, controller, and views are scaffolded, in the form view where a user can create a new maintenance request, the requestDateTime field allows the user to pick the date and time of the request. The ```form.html.erb``` file has the following:
```
<div class="field">
    <%= form.label :requestDateTime %>
    <%= form.datetime_select :requestDateTime%>
</div>
```
The create view for a new maintenance request looks like:
![Maintenance request form with datetime selector.](https://drive.google.com/file/d/1aJKngWXgIW-XYEHWj4siBbQwdvfJ-PE8/view?usp=sharing)