System specs allow you to test functionality that would normally require 
opening a browser window and manually checking the page. 

A really basic system spec could check that there is a phrase on your home page:
```ruby
require 'rails_helper'

RSpec.describe 'Checking the homepage' do
  it 'has some content on the home page' do
    visit '/'
    expect(page).to have_content('Hyrax')
  end
end
```

Notice the `visit` method. You are running Hyrax and in the background and then visiting that page programmatically. You can then check that certain content is present.

System specs use a gem called `capybara` that provides a [set of methods](https://github.com/teamcapybara/capybara#the-dsl) that you can use
to interact with pages: 

This is a slightly more complex example:
```ruby
RSpec.describe 'Searching via the search box on the front page' do
  before do
    image = Image.new(title: ['A Nice Title'], creator: ['Someone, Somewhere'], visibility: 'open')
    image.save
  end

  it 'returns some search results' do
    visit '/'
    fill_in 'q', with: 'Nice'
    click_on 'Go'
    expect(page).to have_content('Someone, Somewhere')
  end
end
```

In this spec we are creating a work and saving it in the `before` block. Then we are visiting the home page using the search bar with the 'Nice' query and expecting that the creator is on the page. 

This is a simple example, but it tests a large amount of functionality. If you omit the `visibility` attribute from your `Image` the spec will fail because the image will not be publicly searchable. 

More complex examples may require additional setup. The following spec creates a user, sets up 
some basic admin sets, workflows, and permissions before interacting with the page. This 
is so that when creating a work, Hyrax is in a state where you can save a work correctly 
from the UI. 

```ruby
# Generated via
#  `rails generate hyrax:work Image`
require 'rails_helper'
include Warden::Test::Helpers

# NOTE: If you generated more than one work, you have to set "js: true"
RSpec.feature 'Create a Image', js: false do
  context 'a logged in user' do
    let(:user_attributes) do
      { email: 'test@example.com' }
    end
    let(:user) do
      User.new(user_attributes) { |u| u.save(validate: false) }
    end
    let(:admin_set_id) { AdminSet.find_or_create_default_admin_set_id }
    let(:permission_template) { Hyrax::PermissionTemplate.find_or_create_by!(source_id: admin_set_id) }
    let(:workflow) { Sipity::Workflow.create!(active: true, name: 'test-workflow', permission_template: permission_template) }

    before do
      # Create a single action that can be taken
      Sipity::WorkflowAction.create!(name: 'submit', workflow: workflow)

      # Grant the user access to deposit into the admin set.
      Hyrax::PermissionTemplateAccess.create!(
        permission_template_id: permission_template.id,
        agent_type: 'user',
        agent_id: user.user_key,
        access: 'deposit'
      )
      login_as user
    end

    scenario do
      visit '/dashboard'
      click_link "Works"
      click_link "Add new work"

      # If you generate more than one work uncomment these lines
      # choose "payload_concern", option: "Image"
      # click_button "Create work"

      expect(page).to have_content "Add New Image"
      click_link "Files" # switch tab
      expect(page).to have_content "Add files"
      expect(page).to have_content "Add folder"
      within('span#addfiles') do
        attach_file("files[]", "#{Hyrax::Engine.root}/spec/fixtures/image.jp2", visible: false)
        attach_file("files[]", "#{Hyrax::Engine.root}/spec/fixtures/jp2_fits.xml", visible: false)
      end
      click_link "Descriptions" # switch tab
      fill_in('Title', with: 'My Test Work')
      fill_in('Creator', with: 'Doe, Jane')
      fill_in('Keyword', with: 'testing')
      select('In Copyright', from: 'Rights statement')

      # With selenium and the chrome driver, focus remains on the
      # select box. Click outside the box so the next line can't find
      # its element
      find('body').click
      choose('image_visibility_open')
      expect(page).to have_content('Please note, making something visible to the world (i.e. marking this as Public) may be viewed as publishing which could impact your ability to')
      check('agreement')

      click_on('Save')
      expect(page).to have_content('My Test Work')
      expect(page).to have_content "Your files are being processed by Hyrax in the background."
    end
  end
end
```


