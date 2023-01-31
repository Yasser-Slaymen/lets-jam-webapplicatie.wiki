Na de ontwerpfase,b en ik verdergegaan naar de bouwfase. Tijdens dit project ben ik bezig geweest met React ,Typescript, hygraph en gsap.

## React.js
"React is a framework for building web applications of all sizes, with a beautiful development experience and flexible filesystem-based routing."
## Hygraph
Ik heb het Headless CMS hygraph gebruikt. Hierbij worden de tabellen met behulp van hygraph gefetched. daarna de data renderen in mijn project. Hier heb ik text, images en title in CMS hygraph geschreven. daarna dit informatie in mijn code ophaalt door de code hierhonder.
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
GSAP (GreenSock Animation Platform) is een krachtige JavaScript library voor het creëren van soepele en performante animaties op webpagina's. Hier heb ik scroll animatie doen en gebruik door gsap from to, waarop tijdens de scrolling de elimanten start schijnt en ook heb ik duration gemaakt om de elementen achter elkar schijnt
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
Hieronder zie je een voorbeeld van wat code die ik heb geschreven voor dit project. Heb ik de informatie die ik uit hygraph heb opgehaald in react code toevoegen.
```javascript 
   <>
              {fourthsections.map((fourth: any) => (
                <div className="fourthcomp" key={fourth.id}>
                  <section className="fourth_listQuestions">
                    
                    <details  ref={details_1}>
                      <summary>How can we help your business?</summary>
                      <p>
                        Lorem ipsum dolor sit,, Lorem ipsum, dolor sit amet
                        consectetur adipisicing elit. Temporibus, eum. eaque.
                        Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet
                        consectetur adipisicing elit. Eum exercitationem
                        architecto totam repellat labore commodi?
                      </p>
                    </details>
                    
                    <details ref={details_2}>
                      <summary>What are the advantages of Bisnext</summary>
                      <p>
                        Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet
                        consectetur adipisicing elit. Eum exercitationem
                        architecto totam repellat labore commodi?
                      </p>
                    </details>
                    
                    <details ref={details_3}>
                      <summary>Let's find an office near you?</summary>
                      <p>
                        Lorem ipsum dolor sit amet consectetur.Lorem ipsum dolor
                        sit amet. Lorem ipsum dolor sit amet consectetur
                        adipisicing elit. Eum exercitationem architecto totam
                        repellat labore commodi?
                      </p>
                    </details>
                    
                    <details ref={details_4}>
                      <summary>How IT consultancy expert work?</summary>
                      <p>
                        Lorem ipsum dolor sit amet.Lorem ipsum dolor sit amet.
                        Lorem ipsum dolor sit amet consectetur adipisicing elit.
                        Eum exercitationem architecto totam repellat labore
                        commodi?
                      </p>
                    </details>
                  </section>
```

