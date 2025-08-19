# Validations with `form_with`

## Objectives

After this lesson, you'll be able to:

- Use `form_with` to build forms tied to models in Rails
- Display validation errors above the form
- Highlight invalid fields using error classes
- Pre-fill form values based on an invalid instance

---

## Introduction

Rails provides three main helpers for building forms: `form_tag`, `form_for`, and `form_with`. As of Rails 5.1+, `form_with` is the recommended, modern approach for both model and non-model forms. It combines the best features of the older helpers and is the most flexible and future-proof option.

In this lesson, we'll focus on using `form_with` to handle validations and display errors in a user-friendly way.

---

## Pre-Filling Form Values

When a form is submitted with invalid data, we want to re-render the form with the user's input preserved. `form_with` makes this easy when working with model-backed forms.

Example:

```erb
<%= form_with model: @person, local: true do |form| %>
  <%= form.label :name %>
  <%= form.text_field :name %>

  <%= form.label :email %>
  <%= form.text_field :email %>

  <%= form.submit "Create Person" %>
<% end %>
```

If `@person` is invalid, the form will be re-rendered with the values the user entered.

---

## Displaying All Errors With `errors.full_messages`

When a model fails validation, its `errors` attribute contains information about what went wrong. The simplest way to show errors is to display them at the top of the form:

```erb
<% if @person.errors.any? %>
  <div id="error_explanation">
    <h2><%= pluralize(@person.errors.count, "error") %> prohibited this person from being saved:</h2>
    <ul>
      <% @person.errors.full_messages.each do |message| %>
        <li><%= message %></li>
      <% end %>
    </ul>
  </div>
<% end %>
```

---

## Highlighting Invalid Fields

Rails will automatically wrap fields with errors in a `div` with the class `field_with_errors`. You can style this class in your CSS to highlight invalid fields.

Example:

```css
.field_with_errors input {
  border-color: red;
}
```

---

## The Whole Picture

Here's a complete example of a form using `form_with` with validation error handling:

```erb
<%= form_with model: @person, local: true do |form| %>
  <% if @person.errors.any? %>
    <div id="error_explanation">
      <h2><%= pluralize(@person.errors.count, "error") %> prohibited this person from being saved:</h2>
      <ul>
        <% @person.errors.full_messages.each do |message| %>
          <li><%= message %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

  <div class="field">
    <%= form.label :name %>
    <%= form.text_field :name %>
  </div>

  <div class="field">
    <%= form.label :email %>
    <%= form.text_field :email %>
  </div>

  <%= form.submit "Create Person" %>
<% end %>
```

---

## Recap

- `form_with` is the modern, recommended helper for all new Rails applications.
- It automatically handles pre-filling values and displaying errors for model-backed forms.
- Use `@model.errors.full_messages` to show all errors at the top of the form.
- Style `.field_with_errors` to highlight invalid fields.


---

## Validation Differences with `form_with`

Compared to `form_for` and `form_tag`, the main validation-related difference with `form_with` is how errors are rendered when using remote (AJAX) forms:

- **Remote (AJAX) Forms:**
  - By default, `form_with` submits forms via AJAX. If validations fail, you need to handle error rendering in your JavaScript response (e.g., using `respond_to` in your controller to render errors as partials or JSON).
  - With `form_for` and `form_tag`, forms submit synchronously and errors are rendered by reloading the page with the invalid object.
  - To keep classic behavior (full page reload and error display), use `local: true` with `form_with`.

All other validation techniques—such as using `@model.errors.full_messages` and highlighting invalid fields—work the same as described in the previous lessons.

For more details, see the [Rails Guides on form helpers](https://guides.rubyonrails.org/form_helpers.html#deprecating-form-for-and-form-tag).
