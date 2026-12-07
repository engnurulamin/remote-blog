<script lang="ts">
	import { get_all_poasts } from "./posts.remote";

  // Quality for all posts
  // const data = await get_all_poasts();
  // console.log(data);

</script>

<div>
  <ul>
    {#each await get_all_poasts() as post (post.id)}
      <li>
        <h6>{post.title}</h6>
        <p>{post.body}</p>
      </li>
    {/each}
    </ul>
</div>