The Yoga framework supports a construct called **FieldPopulators**. For each resource (e.g. User) in your REST API, you have the option of defining a corresponding FieldPopulator. The FieldPopulator allows gives you to precisely configure what resource data will be available to consumers of your API, and it allows you keep that configuration logic separated from your model. 

You create a FieldPopulator by implementing the **FieldPopulator\<T\>** interface, which is typed to your resource. Here is a sample FieldPopulator implementation for the User class:


    public class UserFieldPopulator implements FieldPopulator<User>
    {
        public List<String> getCoreFields()
        {
            return Arrays.asList( "id", "name" );
        }

        public List<String> getSupportedFields()
        {
            return Arrays.asList( "id", "name", "favoriteArtists" );
        }

        public String getUriTemplate()
        {
            return "/user/{id}";
        }
    }