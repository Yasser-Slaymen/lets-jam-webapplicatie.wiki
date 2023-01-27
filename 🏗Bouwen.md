Na de ontwerpfase,b en ik verdergegaan naar de bouwfase. Tijdens dit project ben ik bezig geweest met Sveltekit en Prismic.

## React.js
"React is a framework for building web applications of all sizes, with a beautiful development experience and flexible filesystem-based routing."
## Hygraph
Ik heb het Headless CMS hygraph gebruikt. Hierbij worden de tabellen met behulp van hygraph gefetched. daarna de data renderen in mijn project.
## Code 
Hieronder zie je een voorbeeld van wat code die ik heb geschreven voor dit project.

 * ` 
 // hygraph
  const [fourthsections, setProducts] = useState(null);
  useEffect(() => {
    const fetchProducts = async () => {
      const { fourthsections } = await request(
        "https://api-eu-west-2.hygraph.com/v2/clcyyb4443l3q01t8hceqaruo/master",
        `
          {
            fourthsections {
                  id
                  title
                  multiText
                  secondTitles
                 
                  
            }
          }
        `
      );

      setProducts(fourthsections);
    };

    fetchProducts();
  }, []);
`
