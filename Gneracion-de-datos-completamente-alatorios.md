# Generación de datos aleatorios

Para la generación de datos completamente aleatorios, se utiliza Faker, el cual ya viene integrado con Kraken. Estos datos se generan de forma aleatoria uno por uno en tiempo de ejecución, a diferencia de los demás datos que se generan todos antes de ejecutar los escenarios.

```gherkin
@user1 @web
Scenario: ES1 Como usuario, quiero crear una nueva publicación de blog en la aplicación y verificar que se refleja en el listado exitosamente
  Given I navigate to page "<GHOST_5.80>"
  When I enter email "$email_1"
  And I enter password "$string_1"
  And I click login
  Then I verify that retry button exists
  When I enter email "<USER>"
  And I enter password "<PASSWORD>"
  And I click login
  And I click on posts
  And I click on new post
  And I enter post title "$string_2" in the content field
  And I enter post content "$string_3" in the content field
  When I click publish
  Then I verify that a button with span continue final review exists
  When I click continue, final review
  Then I verify that a button with span Publish post, right now exists
  When I click publish post, right now
  And I click Back to editor
  And I click on posts
  And I click on posts
  Then I verify that a post with text "$$string_2" exists es gherkin
