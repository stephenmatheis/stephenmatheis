<samp>\[Stephen Matheis\](https://stephenmatheis.com)</samp>

```tsx
import Link from 'next/link';
import { Cloaked } from '@/components/Cloaked';
import { CodeBlock } from '@/components/CodeBlock';
import { Client } from './client';
import { Footer } from '@/components/Footer';

export default function Home() {
    return (
        <main>
            <CodeBlock file="app/page.tsx" lang="tsx" path="app" muted />
            <Footer />
            <Cloaked>
                <header>
                    <h1>Stephen Matheis</h1>
                    <p>Front-End Software Engineer</p>
                    <p>Apple</p>
                    <p>Austin, TX</p>
                </header>
                <section>
                    <h2>Links</h2>
                    <a href="https://github.com/stephenmatheis">GitHub</a>
                    <a href="https://codepen.io/stephenmatheis">CodePen</a>
                </section>
                <section>
                    <h2>Code</h2>
                    <Link href="/fizzbuzz">FizzBuzz</Link>
                    <Link href="/blank">Blank</Link>
                </section>
            </Cloaked>
            <Client />
        </main>
    );
}
```
