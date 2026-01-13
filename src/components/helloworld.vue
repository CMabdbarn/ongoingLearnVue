<template>
    <div class="hello">
        <h1>{{ msg }}</h1>
        <h3>Paragraph I</h3>
            <p>Lorem ipsum dolor, sit amet consectetur adipisicing elit. Similique, accusamus a corrupti voluptatibus cupiditate cumque voluptatum hic, ipsam labore officiis quidem expedita, atque quo inventore quaerat veritatis officia cum distinctio.</p>
        <h3>Paragraph II</h3>
            <p>Lorem ipsum dolor, sit amet consectetur adipisicing elit. Similique, accusamus a corrupti voluptatibus cupiditate cumque voluptatum hic, ipsam labore officiis quidem expedita, atque quo inventore quaerat veritatis officia cum distinctio.</p>
        <h3>Paragraph III</h3>
            <p>Lorem ipsum dolor, sit amet consectetur adipisicing elit. Similique, accusamus a corrupti voluptatibus cupiditate cumque voluptatum hic, ipsam labore officiis quidem expedita, atque quo inventore quaerat veritatis officia cum distinctio.</p>
    </div>
</template>

<script>
    export default {
        name: 'helloworld',
        props: {
            msg: String
        }
    }
</script>

<style scoped>
h 3 {
    color:red;
    padding: black;
}
</style>

