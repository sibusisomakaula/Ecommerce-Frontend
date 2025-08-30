<template>
    <div> Add Category</div>  
        <div class="container">
          <div class="row">
            <div class="text-center">
              <h3>Add Category</h3>
        </div>
        </div>  
        <div class="row">
          <div class="col-3"></div> 
          <div class="col-6"> 
            <form>
            <div class="form-group">
              <label >CategoryName</label>
              <input type="text" class="form-control"/>
            </div>
            <div class="form-group">
              <label > Description</label>
              <input type="text" class="form-control"/>
            </div>
            <div class="form-group">
              <label >Image</label>
              <input type="file" class="form-control">
            </div>
            <button type="submit" class="btn btn-primary">Submit</button>
          </form></div> 
          <div class="col-3"></div>
         
        </div>
</div>  
</template>
<script>
export default {
  setup() {},
    
};

</script>
<style scoped></style>