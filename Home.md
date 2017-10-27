Create Book Model.

1.Terminal

rails g model book title:string author:string description:test
rake db:migrate

2.config/routes.rb

Rails.application.routes.draw do
  
  resources :books
  
  root to: 'books#index'

  # For details on the DSL available within this file, see http://guides.rubyonrails.org/routing.html
  end

3.books/edit.html.erb

<h1> Edit book</h1>

<%= form_for @book, url: book_path(@book), html: { multipart: true } do |f| %>
  <p>
    <%= f.label :title %>
    <%= f.text_field :title %>
  </p>

   <p>

  <%= f.file_field :photo %>

    </p> 
  <p>
    <%= f.label :author %>
    <%= f.text_field :author %>
  </p>

  <p>
    <%= f.label :description %>
    <%= f.text_area :description %>
  </p>

  <p>
    <%= f.label :price %>
    <%= f.text_field :price %>
  </p>

  <p>
    <%= f.label :quantity %>
    <%= f.text_field :quantity %>
  </p>

  <p>
    <%= f.label :publisher_id %>
    <%= f.select :publisher_id, Publisher.pluck(:name, :id) %>
  </p>

  <p>
    <%= f.label :category_id %>
    <%= f.select :category_id, Category.pluck(:name, :id) %>
  </p>


  <%= image_tag @book.photo.url(:medium) %>

  <%= f.submit %>

<% end %>
