Tutorial: Aplicación Rails con PostgreSQL e Infinite Scrolling
1. Configuración Inicial del Proyecto
Crear nueva aplicación Rails con PostgreSQL
bashrails new mi_tienda --database=postgresql --css=bootstrap
cd mi_tienda
Configurar la base de datos
Edita config/database.yml:
yaml# config/database.yml
default: &default
  adapter: postgresql
  encoding: unicode
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>

development:
  <<: *default
  database: mi_tienda_development
  username: tu_usuario_postgres
  password: tu_password_postgres
  host: localhost

test:
  <<: *default
  database: mi_tienda_test
  username: tu_usuario_postgres
  password: tu_password_postgres
  host: localhost

production:
  <<: *default
  database: mi_tienda_production
  username: mi_tienda
  password: <%= ENV["MI_TIENDA_DATABASE_PASSWORD"] %>
Crear las bases de datos
bashrails db:create
2. Configurar Hotwire y Pagy
Agregar las gemas necesarias
Agrega a tu Gemfile:
ruby# Gemfile
gem 'pagy'
gem 'faker' # Para generar datos de prueba
Ejecuta:
bashbundle install
Configurar Pagy
Crea el archivo config/initializers/pagy.rb:
ruby# config/initializers/pagy.rb
require 'pagy/extras/countless'
require 'pagy/extras/bootstrap'

Pagy::DEFAULT[:items] = 25
Incluir Pagy en ApplicationController
ruby# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
  include Pagy::Backend
end
Agregar helper de Pagy
En app/helpers/application_helper.rb:
ruby# app/helpers/application_helper.rb
module ApplicationHelper
  include Pagy::Frontend
end
3. Crear el Modelo y Controlador
Generar scaffold para Product
bashrails generate scaffold Product name:string description:text price:decimal
Generar controlador Pages para home
bashrails generate controller Pages home
Migrar la base de datos
bashrails db:migrate
Configurar el modelo
ruby# app/models/product.rb
class Product < ApplicationRecord
  validates :name, presence: true
  validates :price, presence: true, numericality: { greater_than: 0 }
end
Crear datos de prueba
Crea el archivo db/seeds.rb:
ruby# db/seeds.rb
1000.times do |i|
  Product.create!(
    name: "Producto #{i + 1} - #{Faker::Commerce.product_name}",
    description: Faker::Lorem.paragraph,
    price: Faker::Commerce.price(range: 10.0..500.0)
  )
end

puts "Creados #{Product.count} productos"
Ejecuta:
bashrails db:seed
Generar el controlador
Ya tienes el controlador generado con scaffold, ahora modifícalo:
ruby# app/controllers/products_controller.rb
class ProductsController < ApplicationController
  include Pagy::Backend

  def index
    @pagy, @products = pagy_countless(Product.all.order(:id), items: 25)

    respond_to do |format|
      format.html
      format.turbo_stream
    end
  end
end
4. Crear las Vistas
Vista home
erb<!-- app/views/pages/home.html.erb -->
<div class="hero-section bg-primary text-white py-5 mb-5">
  <div class="container text-center">
    <h1 class="display-4">Bienvenido a Mi Tienda</h1>
    <p class="lead">Descubre nuestros productos increíbles</p>
    <%= link_to "Ver Catálogo", catalogo_path, class: "btn btn-light btn-lg" %>
  </div>
</div>

<div class="container">
  <div class="row">
    <div class="col-md-4 mb-4">
      <div class="card">
        <div class="card-body">
          <h5 class="card-title">Productos de Calidad</h5>
          <p class="card-text">Ofrecemos productos de la mejor calidad</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 mb-4">
      <div class="card">
        <div class="card-body">
          <h5 class="card-title">Precios Competitivos</h5>
          <p class="card-text">Los mejores precios del mercado</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 mb-4">
      <div class="card">
        <div class="card-body">
          <h5 class="card-title">Envío Rápido</h5>
          <p class="card-text">Recibe tus productos en tiempo récord</p>
        </div>
      </div>
    </div>
  </div>
</div>
Vista principal HTML
erb<!-- app/views/products/index.html.erb -->
<div class="container">
  <h1 class="mb-4">Catálogo de Productos</h1>
  
  <div class="row">
    <div class="col-12">
      <div id="products" class="row">
        <%= render @products %>
      </div>
      
      <% if @pagy.next.present? %>
        <%= turbo_frame_tag :next_page, 
            src: products_path(page: @pagy.next, format: :turbo_stream), 
            loading: :lazy do %>
          <div class="text-center py-4">
            <div class="spinner-border" role="status">
              <span class="visually-hidden">Cargando...</span>
            </div>
          </div>
        <% end %>
      <% end %>
    </div>
  </div>
</div>
Parcial para cada producto
erb<!-- app/views/products/_product.html.erb -->
<div class="col-md-6 col-lg-4 mb-4">
  <div class="card h-100">
    <div class="card-body">
      <h5 class="card-title"><%= product.name %></h5>
      <p class="card-text"><%= truncate(product.description, length: 100) %></p>
      <p class="card-text">
        <strong class="text-success">$<%= product.price %></strong>
      </p>
    </div>
    <div class="card-footer">
      <small class="text-muted">ID: <%= product.id %></small>
    </div>
  </div>
</div>
Vista Turbo Stream
erb<!-- app/views/products/index.turbo_stream.erb -->
<%= turbo_stream.append :products do %>
  <%= render @products %>
<% end %>

<% if @pagy.next.present? %>
  <%= turbo_stream.replace :next_page do %>
    <%= turbo_frame_tag :next_page, 
        src: products_path(page: @pagy.next, format: :turbo_stream), 
        loading: :lazy do %>
      <div class="text-center py-4">
        <div class="spinner-border" role="status">
          <span class="visually-hidden">Cargando...</span>
        </div>
      </div>
    <% end %>
  <% end %>
<% else %>
  <%= turbo_stream.replace :next_page do %>
    <div class="text-center py-4">
      <p class="text-muted">No hay más productos para mostrar</p>
    </div>
  <% end %>
<% end %>
5. Configurar las Rutas
ruby# config/routes.rb
Rails.application.routes.draw do
  resources :products
  root 'pages#home'
  get 'catalogo', to: 'products#index'
end
6. Implementar Flash Messages
Crear el parcial de flash
erb<!-- app/views/shared/_flash.html.erb -->
<div id="flash">
  <% flash.each do |type, message| %>
    <div class="position-fixed top-0 start-50 translate-middle-x mt-4 text-nowrap bg-white shadow-lg p-3 rounded border flash-message"
         style="z-index: 1050; min-width: 300px;"
         role="alert"
         data-controller="flash"
         data-action="animationend->flash#remove">
      
      <div class="d-flex align-items-center justify-content-between">
        <div class="d-flex align-items-center">
          <% if type == 'notice' %>
            <svg class="me-2 text-success" width="24" height="24" fill="currentColor" viewBox="0 0 20 20">
              <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
            </svg>
          <% else %>
            <svg class="me-2 text-warning" width="24" height="24" fill="currentColor" viewBox="0 0 20 20">
              <path fill-rule="evenodd" d="M8.257 3.099c.765-1.36 2.722-1.36 3.486 0l5.58 9.92c.75 1.334-.213 2.98-1.742 2.98H4.42c-1.53 0-2.493-1.646-1.743-2.98l5.58-9.92zM11 13a1 1 0 11-2 0 1 1 0 012 0zm-1-8a1 1 0 00-1 1v3a1 1 0 002 0V6a1 1 0 00-1-1z" clip-rule="evenodd"></path>
            </svg>
          <% end %>
          
          <span class="<%= type == 'notice' ? 'text-success' : 'text-warning' %> fw-medium">
            <%= message %>
          </span>
        </div>
        
        <button type="button" 
                class="btn-close btn-close-sm ms-3"
                data-action="flash#remove"
                aria-label="Cerrar"></button>
      </div>
    </div>
  <% end %>
</div>
Crear el controlador Stimulus
javascript// app/javascript/controllers/flash_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  connect() {
    // Auto-remove after 5 seconds
    setTimeout(() => {
      this.remove()
    }, 5000)
  }

  remove() {
    this.element.style.animation = "fadeOut 0.5s ease-out forwards"
    setTimeout(() => {
      this.element.remove()
    }, 500)
  }
}
Agregar estilos CSS
css/* app/assets/stylesheets/application.css */

.flash-message {
  animation: fadeIn 0.5s ease-in;
}

@keyframes fadeIn {
  0% {
    opacity: 0;
    transform: translateX(-50%) translateY(-20px);
  }
  100% {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
}

@keyframes fadeOut {
  0% {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
  100% {
    opacity: 0;
    transform: translateX(-50%) translateY(-20px);
  }
}
Actualizar controlador Products
ruby# app/controllers/products_controller.rb
class ProductsController < ApplicationController
  include Pagy::Backend
  before_action :set_product, only: %i[ show edit update destroy ]

  def index
    @pagy, @products = pagy_countless(Product.all.order(:id), items: 25)

    respond_to do |format|
      format.html
      format.turbo_stream
    end
  end

  def show
  end

  def new
    @product = Product.new
  end

  def create
    @product = Product.new(product_params)

    if @product.save
      redirect_to @product, notice: '¡Producto creado exitosamente!'
    else
      render :new, status: :unprocessable_entity, alert: 'Error al crear el producto.'
    end
  end

  def edit
  end

  def update
    if @product.update(product_params)
      redirect_to @product, notice: '¡Producto actualizado exitosamente!'
    else
      render :edit, status: :unprocessable_entity, alert: 'Error al actualizar el producto.'
    end
  end

  def destroy
    @product.destroy
    redirect_to products_url, notice: '¡Producto eliminado exitosamente!'
  end

  private

  def set_product
    @product = Product.find(params[:id])
  end

  def product_params
    params.require(:product).permit(:name, :description, :price)
  end
end
7. Mejorar el Layout
Actualizar el layout principal
erb<!-- app/views/layouts/application.html.erb -->
<!DOCTYPE html>
<html>
  <head>
    <title>Mi Tienda</title>
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>
    
    <%= stylesheet_link_tag "application", "data-turbo-track": "reload" %>
    <%= javascript_importmap_tags %>
  </head>

  <body>
    <%= render "shared/flash" %>
    
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
      <div class="container">
        <%= link_to "Mi Tienda", root_path, class: "navbar-brand" %>
        <div class="navbar-nav ms-auto">
          <%= link_to "Inicio", root_path, class: "nav-link" %>
          <%= link_to "Catálogo", catalogo_path, class: "nav-link" %>
          <%= link_to "Nuevo Producto", new_product_path, class: "nav-link" %>
        </div>
      </div>
    </nav>
    
    <main class="py-4">
      <%= yield %>
    </main>
  </body>
</html>
7. Optimizaciones y Mejoras
Agregar índices a la base de datos
ruby# db/migrate/add_indexes_to_products.rb
class AddIndexesToProducts < ActiveRecord::Migration[7.0]
  def change
    add_index :products, :id
    add_index :products, :created_at
  end
end
Optimizar queries con scope
ruby# app/models/product.rb
class Product < ApplicationRecord
  validates :name, presence: true
  validates :price, presence: true, numericality: { greater_than: 0 }
  
  scope :by_newest, -> { order(created_at: :desc) }
  scope :by_price, -> { order(:price) }
end
Agregar búsqueda
ruby# app/controllers/products_controller.rb
class ProductsController < ApplicationController
  include Pagy::Backend

  def index
    @products_query = Product.all
    
    if params[:search].present?
      @products_query = @products_query.where(
        "name ILIKE ? OR description ILIKE ?", 
        "%#{params[:search]}%", 
        "%#{params[:search]}%"
      )
    end
    
    @pagy, @products = pagy_countless(@products_query.order(:id), items: 25)

    respond_to do |format|
      format.html
      format.turbo_stream
    end
  end
end
8. Ejecutar la Aplicación
bash# Generar el controlador Stimulus para flash messages
./bin/rails stimulus:manifest:update

# Ejecutar el servidor
rails server
Visita http://localhost:3000 y verás tu aplicación funcionando con infinite scrolling.
9. Comandos Útiles
bash# Reiniciar la base de datos
rails db:drop db:create db:migrate db:seed

# Ejecutar la consola de Rails
rails console

# Ver rutas
rails routes

# Generar más datos de prueba
rails db:seed
Características Implementadas

✅ Aplicación Rails con PostgreSQL
✅ Infinite scrolling con Turbo Frames
✅ Paginación eficiente con Pagy
✅ Interfaz responsive con Bootstrap
✅ Carga lazy de contenido
✅ Indicador de carga
✅ Datos de prueba con Faker

¡Tu aplicación ya está lista con infinite scrolling funcionando perfectamente!