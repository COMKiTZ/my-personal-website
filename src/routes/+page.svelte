<script>
    let skills = [
        { icon: '/img/python.svg', name: 'Python' },
        { icon: '/img/js.svg', name: 'JavaScript' },
        { icon: '/img/html.svg', name: 'HTML' },
        { icon: '/img/css.svg', name: 'CSS' },
        { icon: '/img/tailwind.svg', name: 'Tailwind CSS' },
        { icon: '/img/sql.svg', name: 'SQL' },
        { icon: '/img/php.svg', name: 'PHP' },
        { icon: '/img/C.svg', name: 'C' },
        { icon: '/img/flask.svg', name: 'Flask' },
        { icon: '/img/svelte.svg', name: 'Svelte' },
        { icon: '/img/react.svg', name: 'React' }
    ];
</script>

<div class="flex justify-center">
    <div class="bg-[#0C1117] w-300 h-screen mt-20 rounded-t-2xl shadow-[0px_0px_100px_30px_rgba(0,0,0,0.80)] flex items-center flex-col p-5">
        <button class="bg-[#1A202C] text-white p-2.5 rounded-full hover:bg-[#2D3748] transition-colors duration-300 absolute top-26 right-97 shadow-lg">
            <a href="https://www.instagram.com/kittipastt/" target="_blank" rel="noopener noreferrer">
                <img src="/img/instagram.png" alt="instagram" class="w-5 h-5">
            </a>
        </button>
        <button onclick={window.open('https://github.com/COMKiTZ', '_blank')} class="bg-[#1A202C] pl-5 pr-5 text-white p-2 rounded-full hover:bg-[#2D3748] transition-colors duration-300 absolute top-26 right-110 shadow-lg cursor-pointer">View Github</button>
        
        <img src="/img/profile.png" alt="Profile" class="w-40 h-40 mt-15">
        <h1 class="text-3xl font-bold mt-2 font-main bg-clip-text text-transparent bg-linear-to-b from-slate-500 via-white to-slate-500">Hello! I'm Kittipast Taoanon</h1>
        <p class="text-white text-center mt-4 font-main max-w-2xl">I have a strong interest in computer programming. I enjoy transforming creative ideas into practical applications, as programming allows me to turn imagination into reality through innovation and problem-solving.</p>

        <hr class="border-white w-200 my-10">

        <h1 class="text-2xl bg-clip-text text-transparent bg-linear-to-b from-slate-500 via-white to-slate-500 font-bold mt-2 font-main">My skills</h1>
        <div class="flex flex-wrap justify-center gap-4 mt-4">
            {#each skills as skill}
                <div class="bg-[#1A202C] text-white p-3 rounded-lg shadow-md w-40 flex items-center justify-center gap-3 cursor-default hover:bg-[#2D3748] hover:scale-105 transition-all duration-300">
                    <img src={skill.icon} alt={skill.name} class="w-6 h-6">
                    <span>{skill.name}</span>
                </div>
            {/each}
        </div>

        <hr class="border-white w-200 my-10 mt-15">

        <h1 class="text-2xl bg-clip-text text-transparent bg-linear-to-b from-slate-500 via-white to-slate-500 font-bold mt-2 font-main">Projects</h1>

        <div class="flex flex-wrap justify-center gap-4 mt-4 text-white">
            <p>No projects to display.</p>
        </div>
    </div>
</div>