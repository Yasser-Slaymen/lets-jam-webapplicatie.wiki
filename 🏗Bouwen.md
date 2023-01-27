Na de ontwerpfase,b en ik verdergegaan naar de bouwfase. Tijdens dit project ben ik bezig geweest met Sveltekit en Prismic.

## React.js
"React is a framework for building web applications of all sizes, with a beautiful development experience and flexible filesystem-based routing."
## Hygraph
Ik heb het Headless CMS hygraph gebruikt. Hierbij worden de tabellen met behulp van hygraph gefetched. daarna de data renderen in mijn project.
```javascript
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

```

## GSAP
GSAP (GreenSock Animation Platform) is een krachtige JavaScript library voor het creëren van soepele en performante animaties op webpagina's.
```javascript
const ap = useRef();
  const details_1 = useRef();
  const details_2 = useRef();
  const details_3 = useRef();
  const details_4 = useRef();
  useLayoutEffect(() => {
    gsap.registerPlugin(ScrollTrigger);
    let ctx = gsap.context(() => {
      gsap.from(".fourth_portoflio", {
        duration: 2,
        opacity: 0,
        delay: 1,
        start: "top center",
        ease: "steps(5)",
        stagger: 1,
        scrollTrigger: {
          trigger: ".fourth_portoflio",
          start: "top center",
        },
      });

      gsap.fromTo(
        details_1.current,
        { opacity: 0, x: -500 },
        {
          opacity: 1,
          x: 0,
          duration: 3,
          delay: 0,
          ease: "elastic.out(1, .7)",
          scrollTrigger: {
            trigger: details_1.current,
            start: "top center",
            end: "+=500",
            onEnterBack: (self) => console.log("progress:", self.progress),
          },
        }
      );

```
## Code 
Hieronder zie je een voorbeeld van wat code die ik heb geschreven voor dit project.

