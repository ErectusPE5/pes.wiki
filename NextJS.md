# Creating a new project

> We recommend using [pnpm](https://pnpm.io/) as your package manager, as it's faster and more efficient than npm or yarn. If you don't have pnpm installed, you can install it globally by running:
> `npm install -g pnpm`
> To create a Next.js app, open your terminal, [cd](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Understanding_client->side_tools/Command_line#basic_built-in_terminal_commands)into the folder you'd like to keep your project, and run the following command:
> `npx create-next-app@latest nextjs-dashboard --example "https://github.com/vercel/next-learn/tree/main/dashboard/starter-example" --use-pnpm`
> This command uses [create-next-app](https://nextjs.org/docs/app/api-reference/create-next-app), a Command Line Interface (CLI) tool that sets up a Next.js application for you. In the command above, you're also using the --example flag with the [starter example](https://github.com/vercel/next-learn/tree/main/dashboard/starter-example) for this course.

> **Folder structure**
> You'll notice that the project has the following folder structure:
> > * `/app:` Contains all the routes, components, and logic for your application, this is where you'll be mostly working from.
> > * `/app/lib:` Contains functions used in your application, such as reusable utility functions and data fetching functions.
> > * `/app/ui:` Contains all the UI components for your application, such as cards, tables, and forms. To save time, we've pre-styled these components for you.
> > * `/public:` Contains all the static assets for your application, such as images.
> > * `Config Files:` You'll also notice config files such as next.config.js at the root of your application. Most of these files are created and pre-configured when you start a new project using create-next-app. You will not need to modify them in this course.

***

If you're a TypeScript developer: We're manually declaring the data types, but for better type-safety, we recommend [Prisma](https://www.prisma.io/) or [Drizzle](https://orm.drizzle.team/) , which automatically generates types based on your database schema.
Next.js detects if your project uses TypeScript and automatically installs the necessary packages and configuration. Next.js also comes with a [TypeScript plugin](https://nextjs.org/docs/app/building-your-application/configuring/typescript#typescript-plugin) for your code editor, to help with auto-completion and type-safety.

***

Running the development server
Run pnpm i to install the project's packages.
Terminal>pnpm i
Followed by pnpm dev to start the development server.
Terminal>pnpm dev
pnpm dev starts your Next.js development server on port 3000. Let's check to see if it's working.
Open http://localhost:3000/
on your browser. Your home page should look like this, which is intentionally unstyled: Unstyled page with the title 'Acme', a description, and login link.


***
## Tailwind

[Tailwind](https://tailwindcss.com/) is a CSS framework that speeds up the development process by allowing you to quickly write utility classes directly in your TSX markup.
In Tailwind, you style elements by adding class names. For example, adding the class `"text-blue-500"` will turn the `<h1> text blue:`

`<h1 className="text-blue-500">I'm blue!</h1>`

Although the CSS styles are shared globally, each class is singularly applied to each element. This means if you add or delete an element, you don't have to worry about maintaining separate stylesheets, style collisions, or the size of your CSS bundle growing as your application scales.
When you use create-next-app to start a new project, Next.js will ask if you want to use Tailwind. If you select yes, Next.js will automatically install the necessary packages and configure [Tailwind ](https://nextjs.org/learn/dashboard-app/css-styling#tailwind)in your application.

***
## Using the clsx library to toggle class names

There may be cases where you may need to conditionally style an element based on state or some other condition.

[clsx](https://www.npmjs.com/package/clsx) is a library that lets you toggle class names easily. We recommend taking a look at [documentation](https://github.com/lukeed/clsx) for more details, but here's the basic usage:
* Suppose that you want to create an InvoiceStatus component which accepts status. The status can be 'pending' or 'paid'.
* If it's 'paid', you want the color to be green. If it's 'pending', you want the color to be gray.

You can use clsx to conditionally apply the classes, like this:
***
## Other styling solutions

In addition to the approaches we've discussed, you can also style your Next.js application with:
* Sass which allows you to import .css and .scss files.
* CSS-in-JS libraries such as [styled-jsx](https://github.com/vercel/styled-jsx), [styled-components](https://github.com/vercel/next.js/tree/canary/examples/with-styled-components), and [emotion](https://github.com/vercel/next.js/tree/canary/examples/with-emotion).

Take a look at the [CSS documentation](https://nextjs.org/docs/app/building-your-application/styling) for more information.

***
## Why optimize fonts?

Fonts play a significant role in the design of a website, but using custom fonts in your project can affect performance if the font files need to be fetched and loaded.

[Cumulative Layout Shift](https://vercel.com/blog/how-core-web-vitals-affect-seo) is a metric used by Google to evaluate the performance and user experience of a website. With fonts, layout shift happens when the browser initially renders text in a fallback or system font and then swaps it out for a custom font once it has loaded. This swap can cause the text size, spacing, or layout to change, shifting elements around it.
***
## The <Image> component

The <Image> Component is an extension of the HTML <img> tag, and comes with automatic image optimization, such as:

* Preventing layout shift automatically when images are loading.
* Resizing images to avoid shipping large images to devices with a smaller viewport.Lazy loading images by default (images load as they enter the viewport).
* Serving images in modern formats, like [WebP](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#webp) and [AVIF](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#avif_image)
, when the browser supports it.

***
# Recommended reading

There's a lot more to learn about these topics, including optimizing remote images and using local font files. If you'd like to dive deeper into fonts and images, see:
* [Image Optimization Docs](https://nextjs.org/docs/app/building-your-application/optimizing/images)
* [Font Optimization Docs](https://nextjs.org/docs/app/building-your-application/optimizing/fonts)
* [Improving Web Performance with Images (MDN)](https://developer.mozilla.org/en-US/docs/Learn/Performance/Multimedia)
* [Web Fonts (MDN)](https://developer.mozilla.org/en-US/docs/Learn/CSS/Styling_text/Web_fonts)
* [How Core Web Vitals Affect SEO](https://vercel.com/blog/how-core-web-vitals-affect-seo)


***
## Nested routing

> * Next.js uses file-system routing where folders are used to create nested routes. Each folder represents a route segment that maps to a URL segment. 
> * You can create separate UIs for each route using layout.tsx and page.tsx files.
> * `page.tsx `is a special Next.js file that exports a React component, and it's required for the route to be accessible. In your application, you already have a page file: `/app/page.tsx` - this is the home page associated with the route `/`.
> * To create a nested route, you can nest folders inside each other and add `page.tsx` files inside them.  For example:`/app/dashboard/page.tsx` is associated with the `/dashboard path`. 
> * This is how you can create different pages in Next.js: create a new route segment using a folder, and add a `page` file inside it.
> > * By having a special name for `page` files, Next.js allows you to [colocate](https://nextjs.org/docs/app/building-your-application/routing#colocation) UI components, test files, and other related code with your routes. Only the content inside the `page` file will be publicly accessible. For example, the `/ui` and `/lib` folders are colocated inside the `/app` folder along with your routes.
> * One benefit of using layouts in Next.js is that on navigation, only the page components update while the layout won't re-render. This is called [partial rendering](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#4-partial-rendering):
> * Any UI you add to the root layout will be shared across all pages in your application. You can use the root layout to modify your <html> and <body> tags, and add metadata 

### The <Link> component
* In Next.js, you can use the <Link /> Component to link between pages in your application. <Link> allows you to do [client-side navigation](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#how-routing-and-navigation-works) with JavaScript.
* To use the <Link /> component, open /app/ui/`route or page`/nav-links.tsx, and import the Link component from [next/link](https://nextjs.org/docs/app/api-reference/components/link). Then, replace the <a> tag with <Link>:
* The `Link` component is similar to using `<a>` tags, but instead of `<a href="…">`, you use `<Link href="…">`.

**Automatic code-splitting and prefetching**
> * To improve the navigation experience, Next.js automatically code splits your application by route segments. This is different from a traditional React [SPA](https://developer.mozilla.org/en-US/docs/Glossary/SPA), where the browser loads all your application code on initial load.
> * Splitting code by routes means that pages become isolated. If a certain page throws an error, the rest of the application will still work.
> * Furthermore, in production, whenever [<Link>](https://nextjs.org/docs/api-reference/next/link) components appear in the browser's viewport, Next.js automatically prefetches the code for the linked route in the background. By the time the user clicks the link, the code for the destination page will already be loaded in the background, and this is what makes the page transition near-instant!
> * Learn more about [how navigation works](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#how-routing-and-navigation-works).

**Pattern: Showing active links**
> * A common UI pattern is to show an active link to indicate to the user what page they are currently on. To do this, you need to get the user's current path from the URL. Next.js provides a hook called [usePathname()](https://nextjs.org/docs/app/api-reference/functions/use-pathname) that you can use to check the path and implement this pattern.
> * Since [usePathname()](https://nextjs.org/docs/app/api-reference/functions/use-pathname) is a hook, you'll need to turn nav-links.tsx into a Client Component. Add React's "use client" directive to the top of the file, then import usePathname() from next/navigation:

### Read More
* [Colocation](https://nextjs.org/docs/app/building-your-application/routing#colocation)
* [How navigation works](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#how-routing-and-navigation-works).
* `clsx` on [CSS styling](https://nextjs.org/learn/dashboard-app/css-styling) 

***
## Database and Dashboard

### Choosing how to fetch data
####**API layer**
> APIs are an intermediary layer between your application code and database. There are a few cases where you might use an API:
> > * If you're using 3rd party services that provide an API.
> > * If you're fetching data from the client, you want to have an [API layer ](https://nextjs.org/learn/dashboard-app/fetching-data#api-layer)that runs on the server to avoid exposing your database secrets to the client.
> > * In Next.js, you can create API endpoints using Route Handlers.

####**Database queries**
> When you're creating a full-stack application, you'll also need to write logic to interact with your database. For [relational databases](https://aws.amazon.com/relational-database/) like Postgres, you can do this with SQL or with an [ORM](https://vercel.com/docs/storage/vercel-postgres/using-an-orm).
> There are a few cases where you have to write database queries:
> > * When creating your API endpoints, you need to write logic to interact with your database.
> > * If you are using React Server Components (fetching data on the server), you can skip the API layer, and query your database directly without risking exposing your database secrets to the client.

####**Using Server Components to fetch data**
> By default, Next.js applications use React Server Components. Fetching data with Server Components is a relatively new approach and there are a few benefits of using them:
> > * Server Components support promises, providing a simpler solution for asynchronous tasks like data fetching. You can use async/await syntax without reaching out for useEffect, useState or data fetching libraries.
> > * Server Components execute on the server, so you can keep expensive data fetches and logic on the server and only send the result to the client.
> > * As mentioned before, since Server Components execute on the server, you can query the database directly without an additional API layer.

####**Using SQL**
> For your dashboard project, you'll write database queries using the [Vercel Postgres SDK](https://vercel.com/docs/storage/vercel-postgres/sdk) and SQL. There are a few reasons why we'll be using SQL:
> > * SQL is the industry standard for querying relational databases (e.g. ORMs generate SQL under the hood).
> > * Having a basic understanding of SQL can help you understand the fundamentals of relational databases, allowing you to apply your knowledge to other tools.
> > * SQL is versatile, allowing you to fetch and manipulate specific data.
> > * The Vercel Postgres SDK provides protection against [SQL injections](https://vercel.com/docs/storage/vercel-postgres/sdk#preventing-sql-injections).

<strong>You can call `sql` inside any Server Component. But to allow you to navigate the components more easily, we've kept all the data queries in the `/app/lib/data.ts` file, and you can import them into the components.</strong>

**Note:** If you used your own database provider in Chapter 6, you'll need to update the database queries to work with your provider. You can find the queries in /app/lib/data.ts.

####**What are request waterfalls?**
* A "waterfall" refers to a sequence of network requests that depend on the completion of previous requests. In the case of data fetching, each request can only begin once the previous request has returned data. Diagram showing time with sequential data fetching and parallel data fetching

* This pattern is not necessarily bad. There may be cases where you want waterfalls because you want a condition to be satisfied before you make the next request. For example, you might want to fetch a user's ID and profile information first. Once you have the ID, you might then proceed to fetch their list of friends. In this case, each request is contingent on the data returned from the previous request.

* However, this behavior can also be unintentional and impact performance.

####**Parallel data fetching**
* A common way to avoid waterfalls is to initiate all data requests at the same time - in parallel.
* In JavaScript, you can use the [Promise.all()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)
or [Promise.allSettled()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled)
functions to initiate all promises at the same time. For example, in `data.ts`, we're using `Promise.all()` in the `fetchCardData()` function:

By using this pattern, you can:
> * Start executing all data fetches at the same time, which can lead to performance gains.
> * Use a native JavaScript pattern that can be applied to any library or framework.

_However, there is one disadvantage of relying only on this JavaScript pattern: what happens if one data request is slower than all the others?_


####**What is Static Rendering?**
With static rendering, data fetching and rendering happens on the server at build time (when you deploy) or when [revalidating data](https://nextjs.org/docs/app/building-your-application/data-fetching/fetching-caching-and-revalidating#revalidating-data). 

Whenever a user visits your application, the cached result is served. There are a couple of benefits of static rendering:
> * Faster Websites - Prerendered content can be cached and globally distributed. This ensures that users around the world can access your website's content more quickly and reliably.
> * Reduced Server Load - Because the content is cached, your server does not have to dynamically generate content for each user request.
> * SEO - Prerendered content is easier for search engine crawlers to index, as the content is already available when the page loads. This can lead to improved search engine rankings.

Static rendering is useful for UI with no data or data that is shared across users, such as a static blog post or a product page. It might not be a good fit for a dashboard that has personalized data which is regularly updated.

The opposite of static rendering is dynamic rendering.


####**What is Dynamic Rendering?**
* With dynamic rendering, content is rendered on the server for each user at request time (when the user visits the page). There are a couple of benefits of dynamic rendering:
* Real-Time Data - Dynamic rendering allows your application to display real-time or frequently updated data. This is ideal for applications where data changes often.
* User-Specific Content - It's easier to serve personalized content, such as dashboards or user profiles, and update the data based on user interaction.
* Request Time Information - Dynamic rendering allows you to access information that can only be known at request time, such as cookies or the URL search parameters.

####**Simulating a Slow Data Fetch**
* The dashboard application we're building is dynamic.
* However, there is still one problem mentioned in the previous chapter. What happens if one data request is slower than all the others?
* Let's simulate a slow data fetch. In your data.ts file, uncomment the console.log and setTimeout inside fetchRevenue():

####**What is streaming?**
* Streaming is a data transfer technique that allows you to break down a route into smaller "chunks" and progressively stream them from the server to the client as they become ready.
* By streaming, you can prevent slow data requests from blocking your whole page. This allows the user to see and interact with parts of the page without waiting for all the data to load before any UI can be shown to the user.
* Streaming works well with React's component model, as each component can be considered a chunk.
* There are two ways you implement streaming in Next.js:
> 1. At the page level, with the `loading.tsx` file.
> 2. For specific components, with `<Suspense>`.

**Note:**`loading.tsx` is a special Next.js file built on top of Suspense, it allows you to create fallback UI to show as a replacement while page content loads.

**1. Adding loading skeletons**
* A loading skeleton is a simplified version of the UI. Many websites use them as a placeholder (or fallback) to indicate to users that the content is loading. Any UI you add in `loading.tsx` will be embedded as part of the static file, and sent first. Then, the rest of the dynamic content will be streamed from the server to the client.


**1.1 Fixing the loading skeleton bug with route groups**
* Right now, your loading skeleton will apply to the invoices and customers pages as well which are child folders/routes.
* Since `loading.tsx` is a level higher(parent folder/route ) than `/invoices/page.tsx` and `/customers/page.tsx` (child folders/routes) in the file system, it's also applied to those pages.
* We can change this with [Route Groups](https://nextjs.org/docs/app/building-your-application/routing/route-groups). Create a new folder called `/(overview)` inside the `dashboard` folder. Then, move your `loading.tsx` and `page.tsx` files inside the folder:
* Now, the `loading.tsx` file will only apply to your dashboard overview page.
* Route groups allow you to organize files into logical groups without affecting the URL path structure. When you create a new folder using parentheses (), the name won't be included in the URL path. So `/dashboard/(overview)/page.tsx` becomes `/dashboard`.
* Here, you're using a route group to ensure `loading.tsx` only applies to your dashboard overview page. However, you can also use route groups to separate your application into sections (e.g. `(marketing)` routes and `(shop)` routes) or by teams for larger applications.

**2. Streaming a component**
* So far, you're streaming a whole page. But you can also be more granular and stream specific components using React Suspense.
* Suspense allows you to defer rendering parts of your application until some condition is met (e.g. data is loaded). You can wrap your dynamic components in Suspense. Then, pass it a fallback component to show while the dynamic component loads.
* If you remember the slow data request, `fetchRevenue()`, this is the request that is slowing down the whole page. Instead of blocking your whole page, you can use Suspense to stream only this component and immediately show the rest of the page's UI.
* To do so, you'll need to move the data fetch to the component, let's update the code to see what that'll look like:

**2.1 Deciding where to place your Suspense boundaries**
* Where you place your Suspense boundaries will depend on a few things:
> 1. How you want the user to experience the page as it streams.
> 2. What content you want to prioritize.
> 3. If the components rely on data fetching.
* You could stream the whole page like we did with `loading.tsx...` but that may lead to a longer loading time if one of the components has a slow data fetch.
> 1. You could stream every component individually... but that may lead to UI popping into the screen as it becomes ready.
> 2. You could also create a staggered effect by streaming page sections. But you'll need to create wrapper components.

Where you place your suspense boundaries will vary depending on your application. In general, it's good practice to move your data fetches down to the components that need it, and then wrap those components in Suspense. But there is nothing wrong with streaming the sections or the whole page if that's what your application needs.

Don't be afraid to experiment with Suspense and see what works best, it's a powerful API that can help you create more delightful user experiences.

**2.1 Looking ahead**

Streaming and Server Components give us new ways to handle data fetching and loading states, ultimately with the goal of improving the end user experience.

####**Partial Prerendering (PPR).**

**Static vs. Dynamic Routes**
* For most web apps built today, you either choose between static and dynamic rendering for your entire application, or for a specific route. And in Next.js, if you call a [dynamic function](https://nextjs.org/docs/app/building-your-application/routing/route-handlers#dynamic-functions) in a route (like querying your database), the entire route becomes dynamic.
* However, most routes are not fully static or dynamic. For example, consider an [ecommerce site](https://partialprerendering.com/)
. You might want to statically render the majority of the product information page, but you may want to fetch the user's cart and recommended products dynamically, this allows you show personalized content to your users.

**1. What is Partial Prerendering?**
* Next.js 14 introduced an experimental version of Partial Prerendering – a new rendering model that allows you to combine the benefits of static and dynamic rendering in the same route. For example: 
> * When a user visits a route:
> > * A static route shell that includes the navbar and product information is served, ensuring a fast initial load.
> > * The shell leaves holes where dynamic content like the cart and recommended products will load in asynchronously.
> > * The async holes are streamed in parallel, reducing the overall load time of the page.

**2. How does Partial Prerendering work?**
* Partial Prerendering uses React's [Suspense](https://react.dev/reference/react/Suspense) (which you learned about in the previous chapter) to defer rendering parts of your application until some condition is met (e.g. data is loaded).
* The Suspense fallback is embedded into the initial HTML file along with the static content. At build time (or during revalidation), the static content is prerendered to create a static shell. The rendering of dynamic content is postponed until the user requests the route.
* Wrapping a component in Suspense doesn't make the component itself dynamic, but rather Suspense is used as a boundary between your static and dynamic code.

**The great thing about Partial Prerendering is that you don't need to change your code to use it. As long as you're using Suspense to wrap the dynamic parts of your route, Next.js will know which parts of your route are static and which are dynamic.**

**We believe PPR has the potential to [become the default rendering model for web applications](https://vercel.com/blog/partial-prerendering-with-next-js-creating-a-new-default-rendering-model) , bringing together the best of static site and dynamic rendering. However, it is still experimental. We hope to stabilize it in the future and make it the default way of building with Next.js.**

### Summary of Dashboard and Database

> To recap, you've done a few things to optimize data fetching in your application:
> > * Created a database in the same region as your application code to reduce latency between your server and database.
> > * Fetched data on the server with React Server Components. This allows you to keep expensive data fetches and logic on the server, reduces the client-side JavaScript bundle, and prevents your database secrets from being exposed to the client.
> > * Used SQL to only fetch the data you needed, reducing the amount of data transferred for each request and the amount of JavaScript needed to transform the data in-memory.
> > * Parallelize data fetching with JavaScript - where it made sense to do so.
> > * Implemented Streaming to prevent slow data requests from blocking your whole page, and to allow the user to start interacting with the UI without waiting for everything to load.
> > * Move data fetching down to the components that need it, thus isolating which parts of your routes should be dynamic.

## Database [Search and Pagination] 

* Learn how to use the Next.js APIs: useSearchParams, usePathname, and useRouter.
* Implement search and pagination using URL search params.

**URL search params?**

* Use URL search params to manage the search state. This pattern may be new if you're used to doing it with client side state.
* There are a couple of benefits of implementing search with URL params:
> * Bookmarkable and Shareable URLs: Since the search parameters are in the URL, users can bookmark the current state of the application, including their search queries and filters, for future reference or sharing.
> * Server-Side Rendering and Initial Load: URL parameters can be directly consumed on the server to render the initial state, making it easier to handle server rendering.
> * Analytics and Tracking: Having search queries and filters directly in the URL makes it easier to track user behavior without requiring additional client-side logic.

**Adding the search functionality**

These are the Next.js client hooks that you'll use to implement the search functionality:
> * `useSearchParams`- Allows you to access the parameters of the current URL. For example, the search params for this URL `/dashboard/invoices?page=1&query=pending` would look like this: `{page: '1', query: 'pending'}`.
> * `usePathname` - Lets you read the current URL's pathname. For example, for the route `/dashboard/invoices`, `usePathname` would return '/dashboard/invoices'.
> * `useRouter` - Enables navigation between routes within client components programmatically. There are [multiple methods](https://nextjs.org/docs/app/api-reference/functions/use-router#userouter) you can use.

Here's a quick overview of the implementation steps:

> 1. Capture the user's input.
> 2. Update the URL with the search params.
> 3. Keep the URL in sync with the input field.
> 4. Update the table to reflect the search query.


* `URLSearchParams` is a Web API that provides utility methods for manipulating the URL query parameters. Instead of creating a complex string literal, you can use it to get the params string like `?page=1&query=a`.

**Best practice: Debouncing**
> * When we implement search, we're updating the URL on every keystroke, and therefore querying your database on every keystroke! This isn't a problem as our application is small, but imagine if your application had thousands of users, each sending a new request to your database on each keystroke. 
> * Debouncing is a programming practice that limits the rate at which a function can fire. In our case, you only want to query the database when the user has stopped typing.
> * How Debouncing Works:
> > 1. Trigger Event: When an event that should be debounced (like a keystroke in the search box) occurs, a timer starts.
> > 2. Wait: If a new event occurs before the timer expires, the timer is reset.
> > 3. Execution: If the timer reaches the end of its countdown, the debounced function is executed.
> * You can implement debouncing in a few ways, including manually creating your own debounce function. To keep things simple, we'll use a library called [use-debounce](https://www.npmjs.com/package/use-debounce).

**Adding pagination**
* Review Chapter 11 [Pagination](https://nextjs.org/learn/dashboard-app/adding-search-and-pagination#adding-pagination)


## Mutating Data / CrUED

**What are Server Actions?**

> * React Server Actions allow you to run asynchronous code directly on the server. They eliminate the need to create API endpoints to mutate your data. Instead, you write asynchronous functions that execute on the server and can be invoked from your Client or Server Components.

> * Security is a top priority for web applications, as they can be vulnerable to various threats. This is where Server Actions come in. They offer an effective security solution, protecting against different types of attacks, securing your data, and ensuring authorized access. Server Actions achieve this through techniques like POST requests, encrypted closures, strict input checks, error message hashing, and host restrictions, all working together to significantly enhance your app's safety.

**Using forms with Server Actions**

> * In React, you can use the `action` attribute in the `<form>` element to invoke actions. The action will automatically receive the native [FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData)
object, containing the captured data.

**Next.js with Server Actions**
> * Server Actions are also deeply integrated with Next.js [caching](https://nextjs.org/docs/app/building-your-application/caching)
. When a form is submitted through a Server Action, not only can you use the action to mutate data, but you can also revalidate the associated cache using APIs like `revalidatePath` and `revalidateTag`.

### **Creating an invoice**

* Here are the steps you'll take to create a new invoice:

> 1. Create a form to capture the user's input.
> 2. Create a Server Action and invoke it from the form.
> 3. Inside your Server Action, extract the data from the formData object.
> 4. Validate and prepare the data to be inserted into your database.
> 5. Insert the data and handle any errors.
> 6. Revalidate the cache and redirect the user back to invoices page.

* For each step in practice review [Mutating Data](https://nextjs.org/learn/dashboard-app/mutating-data)


**Notice**
> * Good to know: In HTML, you'd pass a URL to the action attribute. This URL would be the destination where your form data should be submitted (usually an API endpoint).
> * However, in React, the action attribute is considered a special prop - meaning React builds on top of it to allow actions to be invoked.
> * Behind the scenes, Server Actions create a POST API endpoint. This is why you don't need to create API endpoints manually when using Server Actions.

**Tip:** If you're working with forms that have many fields, you may want to consider using the [entries()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/entries)
method with JavaScript's [Object.fromEntries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/fromEntries). For example: `const rawFormData = Object.fromEntries(formData.entries())`

**Type validation and coercion**
* To handle type validation, you have a few options. While you can manually validate types, using a type validation library can save you time and effort. For your example, we'll use [Zod](https://zod.dev/), a TypeScript-first validation library that can simplify this task for you.

**Storing values in cents**
> * It's usually good practice to store monetary values in cents in your database to eliminate JavaScript floating-point errors and ensure greater accuracy.

**6. Revalidate and redirect**
* Next.js has a [Client-side Router Cache](https://nextjs.org/docs/app/building-your-application/caching#router-cache) that stores the route segments in the user's browser for a time. Along with [prefetching](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#1-prefetching), this cache ensures that users can quickly navigate between routes while reducing the number of requests made to the server.
* Since you're updating the data displayed in the invoices route, you want to clear this cache and trigger a new request to the server. You can do this with the [revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath) function from Next.js:


### Updating an invoice

The updating invoice form is similar to the create an invoice form, except you'll need to pass the invoice id to update the record in your database. Let's see how you can get and pass the invoice id.

These are the steps you'll take to update an invoice:
> 1. Create a new dynamic route segment with the invoice id.
> 2. Read the invoice id from the page params.
> 3. Fetch the specific invoice from your database.
> 4. Pre-populate the form with the invoice data.
> 5. Update the invoice data in your database.

**1. Create a Dynamic Route Segment with the invoice id**

Next.js allows you to create [Dynamic Route Segments](https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes) when you don't know the exact segment name and want to create routes based on data. This could be blog post titles, product pages, etc. You can create dynamic route segments by wrapping a folder's name in square brackets. For example, [id], [post] or [slug].

**4. Pass the id to the Server Action**
* You cannot pass the id as an argument like so: `<form action={updateInvoice(id)}>`
* Instead, you can pass id to the Server Action using JS bind. This will ensure that any values passed to the Server Action are encoded.

**Similarly to the createInvoice action, here you are:**

> 1. Extracting the data from formData.
> 2. Validating the types with Zod.
> 3. Converting the amount to cents.
> 4. Passing the variables to your SQL query.
> 5. Calling revalidatePath to clear the client cache and make a new server request.
> 6. Calling redirect to redirect the user to the invoice's page.


**Further reading**

* In this chapter, you learned how to use Server Actions to mutate data. You also learned how to use the revalidatePath API to revalidate the Next.js cache and redirect to redirect the user to a new page.

* You can also read more about [security with Server Actions](https://nextjs.org/blog/security-nextjs-server-components-actions)
for additional learning.


**Handling all errors with error.tsx**
* The error.tsx file can be used to define a UI boundary for a route segment. It serves as a catch-all for unexpected errors and allows you to display a fallback UI to your users.


       'use client';
 
       import { useEffect } from 'react';
 
       export default function Error({
         error,
         reset,
       }: {
         error: Error & { digest?: string };
         reset: () => void;
       }) {
         useEffect(() => {
           // Optionally log the error to an error reporting service
           console.error(error);
         }, [error]);
        
         return (
           <main className="flex h-full flex-col items-center justify-center">
             <h2 className="text-center">Something went wrong!</h2>
             <button
               className="mt-4 rounded-md bg-blue-500 px-4 py-2 text-sm text-white transition-colors hover:bg-blue-400"
               onClick={
                 // Attempt to recover by trying to re-render the invoices route
                 () => reset()
               }
             >
               Try again
             </button>
           </main>
         );
       }


* There are a few things you'll notice about the code above:
> * "use client" - error.tsx needs to be a Client Component.
> * It accepts two props:
> > * error: This object is an instance of JavaScript's native [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) object.
> > * reset: This is a function to reset the error boundary. When executed, the function will try to re-render the route segment.

* **Note:** The `error.tsx` file serves as a catch-all for unexpected errors and allows you to display a fallback UI to your users.

**Handling 404 errors with the notFound function**

* Another way you can handle errors gracefully is by using the notFound function. While `error.tsx` is useful for catching all errors, notFound can be used when you try to fetch a resource that doesn't exist.
 
* For example, if you visit edit with the fake UUID that doesn't exist in your database. You'll immediately `error.tsx` kicks in because this is a child route `/invoice(parent route)` where `error.tsx` is defined.

* However, if you want to be more specific, you can show a 404 error to tell the user the resource they're trying to access hasn't been found.

* Steps to use `notFound` to handle on `[id]/edit/page.tsx`.
> 1. Import `notFound` function `import { notFound } from 'next/navigation'`
> 2. Call `notFound` function at where to handle it like  `if (!invoice) { notFound(); }`
> 3. Create a `not-found.tsx` file inside the `[id]/edit` folder which will `[id]/edit/not-found.tsx`.
> 4. Then, inside `the not-found.tsx` file, paste the following the code:


       import Link from 'next/link';
       import { FaceFrownIcon } from '@heroicons/react/24/outline';
 
       export default function NotFound() {
         return (
           <main className="flex h-full flex-col items-center justify-center gap-2">
             <FaceFrownIcon className="w-10 text-gray-400" />
             <h2 className="text-xl font-semibold">404 Not Found</h2>
             <p>Could not find the requested invoice.</p>
             <Link
               href="/dashboard/invoices"
               className="mt-4 rounded-md bg-blue-500 px-4 py-2 text-sm text-white transition-colors hover:bg-blue-400"
             >
               Go Back
             </Link>
           </main>
         );
       }


**Further reading**

* To learn more about error handling in Next.js, check out the following documentation:
> * [Error Handling](https://nextjs.org/docs/app/building-your-application/routing/error-handling)
> * [error.js API Reference](https://nextjs.org/docs/app/api-reference/file-conventions/error)
> * [notFound() API Reference](https://nextjs.org/docs/app/api-reference/functions/not-found)
> * [not-found.js API Reference](https://nextjs.org/docs/app/api-reference/file-conventions/not-found)




## Improving Accessibility & Server side validation

### **What is accessibility?**

* Accessibility refers to designing and implementing web applications that everyone can use, including those with disabilities. It's a vast topic that covers many areas, such as keyboard navigation, semantic HTML, images, colors, videos, etc.

* If you'd like to learn more about accessibility, we recommend the [Learn Accessibility](https://web.dev/learn/accessibility/)
course by [web.dev](https://web.dev/).

* Accessibility features available in Next.js and some common practices to make your applications more accessible.

**Using the ESLint accessibility plugin in Next.js**
* Next.js includes the [eslint-plugin-jsx-a11y](https://www.npmjs.com/package/eslint-plugin-jsx-a11y) plugin in its ESLint config to help catch accessibility issues early. For example, this plugin warns if you have images without `alt` text, use the `aria-*` and `role` attributes incorrectly, and more.
* Optionally, if you would like to try this out, add `"lint": "next lint"` as a script in your package.json file: Then run pnpm lint in your terminal:
* This will guide you through installing and configuring ESLint for your project. If you were to run pnpm lint now, you should see the following output: `✔ No ESLint warnings or errors`

**Improving form accessibility**

There are three things we're already doing to improve accessibility in our forms:
> * Semantic HTML: Using semantic elements (`<input>`, `<option>`, etc) instead of `<div>`. This allows assistive technologies (AT) to focus on the input elements and provide appropriate contextual information to the user, making the form easier to navigate and understand.
> * Labelling: Including `<label>` and the `htmlFor` attribute ensures that each form field has a descriptive text label. This improves AT support by providing context and also enhances usability by allowing users to click on the label to focus on the corresponding input field.
> * Focus Outline: The fields are properly styled to show an outline when they are in focus. This is critical for accessibility as it visually indicates the active element on the page, helping both keyboard and screen reader users to understand where they are on the form. You can verify this by pressing tab.

These practices lay a good foundation for making your forms more accessible to many users. However, they don't address form validation and errors.

### **Form validation**

**Client-Side validation**

* There are a couple of ways you can validate forms on the client. The simplest would be to rely on the form validation provided by the browser by adding the required attribute to the <input> and <select> elements in your forms. 

* This approach is generally okay because some ATs support browser validation.

**Server-Side validation**

* By validating forms on the server, you can:
> * Ensure your data is in the expected format before sending it to your database.
> * Reduce the risk of malicious users bypassing client-side validation.
> * Have one source of truth for what is considered valid data.

* In your `create-form.tsx` component, import the `useActionState` hook from react. Since `useActionState` is a hook, you will need to turn your form into a Client Component using `"use client"` directive:

* Inside your Form Component, the useActionState hook:
> * Takes two arguments: (action, initialState).
> * Returns two values: [state, formAction] - the form state, and a function to be called when the form is submitted.

* Pass your createInvoice action as an argument of useActionState, and inside your <form action={}> attribute, call formAction.

* Inside your Form Component, the `useActionState` hook:
> * Takes two arguments: `(action, initialState)`.
> * Returns two values: `[state, formAction]` - the form state, and a function to be called when the form is submitted.
* Pass your `createInvoice` action as an argument of `useActionState`, and inside your `<form action={}>` attribute, call `formAction`.
* The `initialState` can be anything you define, in this case, create an object with two empty keys: `message` and `errors`, and import the State type from your `actions.ts` file:

* [Review for More](https://nextjs.org/learn/dashboard-app/improving-accessibility)



## Authentication

### What is authentication?

Authentication is a key part of many web applications today. It's how a system checks if the user is who they say they are.

A secure website often uses multiple ways to check a user's identity. For instance, after entering your username and password, the site may send a verification code to your device or use an external app like Google Authenticator. This 2-factor authentication (2FA) helps increase security. Even if someone learns your password, they can't access your account without your unique token.
Authentication vs. Authorization

In web development, authentication and authorization serve different roles:

> * Authentication is about making sure the user is who they say they are. You're proving your identity with something you have like a username and password.
> * Authorization is the next step. Once a user's identity is confirmed, authorization decides what parts of the application they are allowed to use.

So, authentication checks who you are, and authorization determines what you can do or access in the application.


**NextAuth.js**

We will be using NextAuth.js

to add authentication to your application. [NextAuth.js ](https://nextjs.org/learn/dashboard-app/adding-authentication#nextauthjs)abstracts away much of the complexity involved in managing sessions, sign-in and sign-out, and other aspects of authentication. While you can manually implement these features, the process can be time-consuming and error-prone. [NextAuth.js](https://nextjs.authjs.dev/) simplifies the process, providing a unified solution for auth in Next.js applications.


**Setting up NextAuth.js**

* Install NextAuth.js by running the following command in your terminal: `pnpm i next-auth@beta`
* Next, generate a secret key for your application. This key is used to encrypt cookies, ensuring the security of user sessions. You can do this by running the following command in your terminal: `openssl rand -base64 32`
* Then, in your .env file, add your generated key to the AUTH_SECRET variable: `AUTH_SECRET=your-secret-key`

**Note:** For auth to work in production, you'll need to update your environment variables in your Vercel project too. Check out this [guide](https://vercel.com/docs/projects/environment-variables) on how to add environment variables on Vercel.


***
**Additional**

* Page components [accept a prop called searchParams](https://nextjs.org/docs/app/api-reference/file-conventions/page), so you can pass the current URL params to the <Table> component.

**UUIDs vs. Auto-incrementing Keys**

* We use UUIDs instead of incrementing keys (e.g., 1, 2, 3, etc.). This makes the URL longer; however, UUIDs eliminate the risk of ID collision, are globally unique, and reduce the risk of enumeration attacks - making them ideal for large databases.
* However, if you prefer cleaner URLs, you might prefer to use auto-incrementing keys.


***

_How to implement parallel data fetching using a JavaScript Pattern._
## Resource Link
* Placeholder data 3rd party service like [mockAPI](https://mockapi.io/).
* [Taliwindcss](https://tailwindcss.com/) Rapidly build modern websites without ever leaving your HTML.
* [clsx](https://www.npmjs.com/package/clsx) is a library that lets you toggle class names easily.Take a look at [documentation](https://github.com/lukeed/clsx) for more details,
* [Cumulative Layout Shift](https://vercel.com/blog/how-core-web-vitals-affect-seo) is a metric used by Google to evaluate the performance and user experience of a website.
* [Taliwind Font](https://tailwindcss.com/docs/font-smoothing)
* See the documentation for [adding multiple fonts](https://nextjs.org/docs/app/building-your-application/optimizing/fonts#using-multiple-fonts) and the [full list of options](https://nextjs.org/docs/app/api-reference/components/font#font-function-arguments).
* Visit the [Google Fonts](https://fonts.google.com/)website and search for Lusitana to see what options are available.
* Modern formats [WebP](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#webp),[AVIF](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#avif_image)
* [Image Optimization Docs](https://nextjs.org/docs/app/building-your-application/optimizing/images)
* [Font Optimization Docs](https://nextjs.org/docs/app/building-your-application/optimizing/fonts)
* [Improving Web Performance with Images (MDN)](https://developer.mozilla.org/en-US/docs/Learn/Performance/Multimedia)
* [Web Fonts (MDN)](https://developer.mozilla.org/en-US/docs/Learn/CSS/Styling_text/Web_fonts)
* [How Core Web Vitals Affect SEO](https://vercel.com/blog/how-core-web-vitals-affect-seo)
* [FormData methods](https://developer.mozilla.org/en-US/docs/Web/API/FormData/append)
* [XMLHttpRequest API](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API)
* [A-Z Web APIs](https://developer.mozilla.org/en-US/docs/Web/API)
* [Zod TypeScript First Validator](https://zod.dev/)
* [Learn Accessibility](https://web.dev/learn/accessibility/)
* [web.dev](https://web.dev/)
* [WebP Image file type and format guide](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#webp)
* [AVIF  Image file type and format guide](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#avif_image)
* [Image file type and format guide](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types)
* [Web Fonts (MDN)](https://developer.mozilla.org/en-US/docs/Learn/CSS/Styling_text/Web_fonts)
* [How Core Web Vitals Affect SEO (Vercel)](https://vercel.com/blog/how-core-web-vitals-affect-seo)
* [SPA (Single-page application) (MDN)](https://developer.mozilla.org/en-US/docs/Glossary/SPA)
* [Relational Database](https://aws.amazon.com/relational-database/)
* [Orm Vercel](https://vercel.com/docs/storage/vercel-postgres/using-an-orm)
* [JavaScript Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
* [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)
* [OAuth Credentials provider](https://authjs.dev/getting-started/providers/oauth-tutorial)
* [Email Credentials provider](https://authjs.dev/getting-started/providers/email-tutorial)
* [Auth.js Authentication for the Web. Free and open source.](https://authjs.dev/)


## Lastly

Next.js has many other features. It's designed to help you build small side projects, your next startup idea, or even large-scale applications with your team.

Here are some resources to continue exploring Next.js:
> * [Next.js Documentation](https://nextjs.org/docs)
> * [Next.js Templates](https://vercel.com/templates/next.js)
> * [Admin Dashboard Template](https://vercel.com/templates/next.js/admin-dashboard-tailwind-postgres-react-nextjs)
> * [Next.js Commerce](https://vercel.com/templates/next.js/nextjs-commerce)
> * [Blog Starter Kit](https://vercel.com/templates/next.js/blog-starter-kit)
> * [AI Chatbot](https://vercel.com/templates/next.js/nextjs-ai-chatbot)
> * [Image Gallery Starter](https://vercel.com/templates/next.js/image-gallery-starter)
> * [Next.js Repository](https://github.com/vercel/next.js)
> * [Vercel YouTube](https://www.youtube.com/@VercelHQ/videos)


## Terminologies and Remember
* fallback
* callback
* hole
* [Suspense](https://react.dev/reference/react/Suspense)
* [Partial prerendering](https://vercel.com/blog/partial-prerendering-with-next-js-creating-a-new-default-rendering-model)
, bringing t
* [Dynamic Functions](https://nextjs.org/docs/app/building-your-application/routing/route-handlers#dynamic-functions)
* [Colocation](https://nextjs.org/docs/app/building-your-application/routing#colocation)
* Enable PPR for your Next.js app by adding the [ppr](https://rc.nextjs.org/docs/app/api-reference/next-config-js/ppr)
option to your next.config.mjs file:
* event listeners and hooks
* `defaultValue` vs. `value` / Controlled vs. Uncontrolled
* asynchronous code
* Client components 
* Server components
* Server Action

## Workout with NextJS
* [Symfony 1.x  Jobeet](https://symfony.com/legacy/doc/jobeet?orm=Propel)
* [Symfony 2.8 Jobeet](https://medium.com/@dragosholban/symfony-2-8-jobeet-day-1-starting-up-the-project-9e9c2e70c6ab)
* [Symfony 4.2 Jobeet](https://jobeet-tutorial.readthedocs.io/en/latest/)
* [Docker](https://www.docker.com/)
* [Git](https://git-scm.com/)
* [Vagrant](https://www.vagrantup.com/) and [V-App](https://app.vagrantup.com/ubuntu/boxes/xenial64)

## In Only NextJS
* 'next/navigation'