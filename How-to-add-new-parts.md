1.
`class OpticalDrive < PcPart`
	`has_many :optical_drive_builds`
	`has_many :builds, through: :optical_drive_builds`
`end`
2.
`class OpticalDriveBuild < ActiveRecord::Base`
	`belongs_to :optical_drive`
	`belongs_to :market_status`
`end`
3.
`class Build < ActiveRecord::Base`
  `...`
  `has_many :optical_drive_builds`
  `has_many :optical_drives, :through => :optical_drive_builds #,:class_name => :OpticalDrive`
  `...`
`end`
4.
`class OpticalDrivesController < ParentProductController`
	`def show`
		`@optical_drive = OpticalDrive.find(params[:id])`
	`end`

`end`

5. show.html.erb


`<div class="col-md-8">`

  `<p id="notice"><%= notice %></p>`
  `<%= render "layouts/product_carousel", pictures:@optical_drive.product.pictures %>`

  `<h3>Specification of <%= @optical_drive %>:</h3>`
  `<table class="parts" class="display" cellspacing="0" width="100%">`
    `<thead>`
    `<tr>`

      `<th>Feature</th>`
      `<th>Specifications</th>`

    `</tr>`
    `</thead>`

    `<tbody>`
    `<tr>`
      `<td>Manufacturer:</td>`
      `<td><%=  @optical_drive.product.manufacturer   %></td>`
    `</tr>`

    `<tbody>`
  `</table>`
`</div>`

`<div class="col-md-4 add_build_col">`
`<%=render 'layouts/add_to_build', :form_link=>add_optical_drive_path(@optical_drive), :product =>@optical_drive.product, blank_product_icon: optical_drive_blank_icon %>`
`</div>`

6. grid/motherboard_grid.rb
`class MotherboardsGrid<PcPartGrid`
  `scope do`
    `Motherboard`
  `end`
  
  `scope_and_columns(url_columns=[:chipset],mandatory_columns=[:max_memory, :memory_slot_num])`

`end`
7. index.html.erb
`<p id="notice"><%= notice %></p>`

`<div class="col-md-12"><h1>Listing Memories`
	`<p id="loading"></p>`
	
	`</h1>`
	`</div>`
`<%=render "products/product_index", grid: @grid, product: OpticalDrive %>`