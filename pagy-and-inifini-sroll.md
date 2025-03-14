# codigo de controlado por defecto


 
```

 class AddressesController < ApplicationController
  before_action :set_address, only: %i[ show edit update destroy ]

  # GET /addresses or /addresses.json
  def index
    @addresses = Address.all
  end

  # GET /addresses/1 or /addresses/1.json
  def show
  end

  # GET /addresses/new
  def new
    @address = Address.new address_params
  end

  # GET /addresses/1/edit
  def edit
  end

  # POST /addresses or /addresses.json
  def create
    @address = Address.new(address_params)

    respond_to do |format|
      if @address.save
        format.html { redirect_to @address, notice: "Address was successfully created." }
        format.json { render :show, status: :created, location: @address }
      else
        format.html { render :new, status: :unprocessable_entity }
        format.json { render json: @address.errors, status: :unprocessable_entity }
      end
    end
  end

  # PATCH/PUT /addresses/1 or /addresses/1.json
  def update
    respond_to do |format|
      if @address.update(address_params)
        format.html { redirect_to @address, notice: "Address was successfully updated." }
        format.json { render :show, status: :ok, location: @address }
      else
        format.html { render :edit, status: :unprocessable_entity }
        format.json { render json: @address.errors, status: :unprocessable_entity }
      end
    end
  end

  def destroy
    @address.destroy!
  
    respond_to do |format|
    
  
      format.html { redirect_to addresses_path, status: :see_other, notice: "Address was successfully destroyed." }
      format.json { head :no_content }
    end
  end
  

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_address
      @address = Address.find(params.expect(:id))
    end

    # Only allow a list of trusted parameters through.
    def address_params
    #  params.expect(address: [ :country, :state, :city, :details ])
    params.fetch(:address, {}).permit(:country, :state, :city, :details)
    end
end

```


# Primer paso en el index

```


  # GET /addresses or /addresses.json
 # GET /addresses or /addresses.json
def index
  @addresses = Address.all

  # Permite los parámetros de búsqueda para la consulta de direcciones
  search_params = params.permit(:format, :page, q: [:street_or_city_or_zip_code_cont])
  @q = Address.ransack(search_params[:q])

  # Realiza la búsqueda y obtiene los resultados
  addresses = @q.result(distinct: true).order(created_at: :asc)

  # Aplica paginación
  @pagy, @addresses = pagy_countless(addresses, items: 2)
end





```


Explicación:
Filtrado y Permisos de Parámetros:

q: [:street_or_city_or_zip_code_cont]: Se está permitiendo que la búsqueda se realice sobre el campo de la dirección, la ciudad o el código postal. Puedes añadir o modificar estos campos según lo que necesites.
Ransack:

Utilizamos ransack para realizar las búsquedas de forma dinámica sobre los atributos de la dirección (en este caso street, city, zip_code).
Paginación:

Usamos pagy_countless para la paginación sin contar el total de elementos (lo cual es útil si tienes un conjunto de datos grande o indeterminado).
Orden:

El orden de los resultados es por created_at de forma ascendente, pero puedes cambiar el orden si es necesario.


# In Your View 

 
```
<%= search_form_for @q do |f| %>

  # Search if the name field contains...
  <%= f.label :name_cont %>
  <%= f.search_field :name_cont %>

  # Search if an associated articles.title starts with...
  <%= f.label :articles_title_start %>
  <%= f.search_field :articles_title_start %>

  # Attributes may be chained. Search multiple attributes for one value...
  <%= f.label :name_or_description_or_email_or_articles_title_cont %>
  <%= f.search_field :name_or_description_or_email_or_articles_title_cont %>

  <%= f.submit %>
<% end %>


 
```


# primer cambio en index 
El orden de las publicaciones y el primer cambio
```
   # GET /addresses or /addresses.json
 def index
  @q = Address.ransack(params[:q]) # Filtro para búsqueda
  @addresses = @q.result(distinct: true).order(created_at: :asc) # Ordena los resultados
end
```

# Ahora el codigo Search bar 

 Y se pega en el index 
```
<%= search_form_for @q do |f| %>

  # Search if the name field contains...
  <%= f.label :name_cont %>
  <%= f.search_field :name_cont %>

  # Search if an associated articles.title starts with...
  <%= f.label :articles_title_start %>
  <%= f.search_field :articles_title_start %>

  # Attributes may be chained. Search multiple attributes for one value...
  <%= f.label :name_or_description_or_email_or_articles_title_cont %>
  <%= f.search_field :name_or_description_or_email_or_articles_title_cont %>

  <%= f.submit %>
<% end %>

 
```

# Se agrega al index 
Y se refactoriza 

```

  <%= search_form_for @q do |f| %>
    <div>
      <%= f.label :country_or_state_or_city_cont, "Search by Country, State, or City" %>
      <%= f.search_field :country_or_state_or_city_cont, class: "w-full p-2 border border-gray-300 rounded-md" %>
    </div>
    <%= f.submit "Search", class: "mt-2 px-4 py-2 bg-blue-600 hover:bg-blue-500 text-white rounded-md" %>
  <% end %>


```


# Y se hace un cambio en el modelo 
uno es de la asocioacion y otro   de los parametros

```

class AddressesController < ApplicationController
  before_action :set_address, only: %i[ show edit update destroy ]

  def index
    @q = Address.ransack(params[:q])
    @addresses = @q.result(distinct: true).order(created_at: :asc)
  end
  
  # GET /addresses/1 or /addresses/1.json
  def show
  end

  # GET /addresses/new
  def new
    @address = Address.new address_params
  end

  # GET /addresses/1/edit
  def edit
  end

  # POST /addresses or /addresses.json
  def create
    @address = Address.new(address_params)

    respond_to do |format|
      if @address.save
        format.html { redirect_to @address, notice: "Address was successfully created." }
        format.json { render :show, status: :created, location: @address }
      else
        format.html { render :new, status: :unprocessable_entity }
        format.json { render json: @address.errors, status: :unprocessable_entity }
      end
    end
  end

  # PATCH/PUT /addresses/1 or /addresses/1.json
  def update
    respond_to do |format|
      if @address.update(address_params)
        format.html { redirect_to @address, notice: "Address was successfully updated." }
        format.json { render :show, status: :ok, location: @address }
      else
        format.html { render :edit, status: :unprocessable_entity }
        format.json { render json: @address.errors, status: :unprocessable_entity }
      end
    end
  end

  def destroy
    @address.destroy!
  
    respond_to do |format|
    
  
      format.html { redirect_to addresses_path, status: :see_other, notice: "Address was successfully destroyed." }
      format.json { head :no_content }
    end
  end
  

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_address
      @address = Address.find(params.expect(:id))
    end

    # Only allow a list of trusted parameters through.
    def address_params
    #  params.expect(address: [ :country, :state, :city, :details ])
    params.fetch(:address, {}).permit(:country, :state, :city, :details)
    end
end
```







