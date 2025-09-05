<template>
  <div id="app" class="menu">
    <div class="user_panel">
      <button @click="addDiv" class="AddDiv">Добавить</button>
      <span class="DivNumbers">Количество добавленых картин: {{ divs.length }}</span>
    </div>

    <div class="Divplace">
      <div v-for="(div, index) in divs" :key="index" class="CardDiv">
      <button @click="deleteDiv(index)" class="DeleteBut">X</button>
      
      <div class="Content">
        <p v-if="!div.isEdit" @dblclick="startEdit(index)" class="TitleName">{{ div.content || 'NONAME' }}</p>
        <input v-else v-model="div.editcontent" @keyup.enter="saveEdit(index)" @blur="saveEdit(index)" class="content-input" placeholder="Введите название..." ref="contentinputs"/>
        
        <img v-if="div.image" :src="div.image" class="div-image" alt="Загруженное изображение">
        
        <div class="image-upload-section">
          <label class="upload-label">
            Загрузить изображение
            <input 
              type="file" 
              accept="image/*" 
              @change="onImageUpload($event, index)"
              class="file-input"
            >
          </label>
          
          <div v-if="div.image" class="image-controls">
            <button @click="removeImage(index)" class="remove-image-btn">Удалить изображение</button>
          </div>
        </div>
      </div>
      
      <div class="buttones">
        <button @click="toggleEdit(index)" class="editbtn" :class="{active: div.isEdit}">
          {{ div.isEdit ? 'Сохранить' : 'Редактировать' }}
        </button>
      </div>
    </div>
    </div>
    
  </div>
</template>

<script>
export default {
  name: 'App',

  mounted(){
    document.body.style.background = 'linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%)';
  },

  data() {
    return {
      divs: []
    }
  },
  methods: {
    addDiv() {
      this.divs.push({
        id: Date.now(), 
        content:'', 
        editcontent:'', 
        image:'', 
        isEdit: false
      });
    },
    
    deleteDiv(index){
      this.divs.splice(index, 1);
    },

    toggleEdit(index){
      const div = this.divs[index];

      if (div.isEdit) {
        div.content = div.editcontent;
        div.isEdit = false;
      } else {
        div.isEdit = true;
        div.editcontent = div.content;

        this.$nextTick(() => {
          const inputs = this.$refs.contentinputs;
          if (inputs && inputs[index]) {
            inputs[index].focus();
          }
        });
      }
    },

    startEdit(index){
      if (!this.divs[index].isEdit) {
        this.toggleEdit(index);
      }
    },

    saveEdit(index){
      if (this.divs[index].isEdit){
        this.toggleEdit(index);
      }
    },

    onImageUpload(event, index) {
      const file = event.target.files[0];
      if (file && file.type.startsWith('image/')) {
        const reader = new FileReader();
        reader.onload = (e) => {
          this.divs[index].image = e.target.result;
        };
        reader.readAsDataURL(file);
        
        event.target.value = '';
      }
    },

    removeImage(index) {
      this.divs[index].image = '';
    }
  }
}
</script>

<style>
.menu{
  display:flex;
  flex-wrap: wrap;
  gap: 1vw;
}

.user_panel{
  display:flex;
  text-align: center;
  align-items: center;
  width: 99vw;
  height: 4vw;
  gap: 1vw;
  background-color: rgb(20,20,20);
  border-radius: 1vw;
}

.Divplace{
  display: flex;
  flex-wrap: wrap;
}

.AddDiv{
  width: 5vw;
  height: 3vw;
  border: 0.3vw solid rgb(210,210,210);
  border-radius: 1vw;
  background-color: rgb(50,50,50);
  color: rgb(255,255,255);
  cursor: pointer;
  margin-left: 1vw;
}

.AddDiv:hover{
  border: 0.3vw solid rgb(190, 224, 145);
  color: rgb(190, 224, 145);
}

.DivNumbers{
  display: flex;
  align-items: center;
  text-align: center;
  justify-content: center;
  width: 15vw;
  height: 2.5vw;
  border: 0.3vw solid rgb(210,210,210);
  border-radius: 1vw;
  background-color: rgb(50,50,50);
  color: rgb(255,255,255);
}

.CardDiv{
  width: 20vw;
  height: auto;
  min-height: 40vw;
  background-color: rgb(60,60,60);
  padding: 15px;
  margin: 2vw 5vw;
  border-radius: 2vw;
  color: rgb(180,180,180);
  font-family: Arial;
  font-size: 16px;
  border: 0.5vw solid rgb(40,40,40);
  transition: ease 0.3s;
  position: relative;
  display: flex;
  flex-direction: column;
}

.CardDiv:hover{
  border: 0.5vw solid rgb(90, 29, 29);
}

.CardDiv:hover .TitleName {
  font-size: 32px;
}

.Content{
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 15px;
}

.TitleName{
  margin-top: auto;
  padding: 1vw;
  text-align: center;
  transition: ease 0.3s;
  word-break: break-word;
}

.content-input{
  padding: 1vw;
  text-align: center;
  color: rgb(210,210,210);
  background-color: rgb(60,60,60);
  border: 1px solid rgb(90,90,90);
  border-radius: 0.5vw;
  transition: ease 0.3s;
  cursor: pointer;
  font-family: Arial;
}

.content-input:focus {
  border-color: rgb(190, 224, 145);
  outline: none;
}

.div-image {
  max-width: 100%;
  max-height: 200px;
  border-radius: 1vw;
  margin: 0 auto;
  display: block;
  border: 2px solid rgb(90,90,90);
  object-fit: contain;
}

.image-upload-section {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: auto;
}

.upload-label {
  padding: 0.8vw 1vw;
  background: rgb(80,80,80);
  color: rgb(210,210,210);
  border-radius: 0.5vw;
  cursor: pointer;
  text-align: center;
  border: 1px solid rgb(90,90,90);
  transition: ease 0.3s;
  font-size: 14px;
}

.upload-label:hover {
  background: rgb(90,90,90);
  color: rgb(190, 224, 145);
  border-color: rgb(190, 224, 145);
}

.file-input {
  display: none;
}

.image-controls {
  display: flex;
  justify-content: center;
}

.remove-image-btn {
  padding: 0.5vw 1vw;
  background: rgb(155, 33, 33);
  color: white;
  border: none;
  border-radius: 0.5vw;
  cursor: pointer;
  font-size: 12px;
  transition: ease 0.3s;
}

.remove-image-btn:hover {
  background: rgb(180, 40, 40);
  transform: scale(1.05);
}

.buttones{
  display: flex;
  flex-direction: column;
  margin-top: auto;
}

.editbtn{
  padding: 1vw;
  text-align: center;
  color: rgb(210,210,210);
  background-color: rgb(80,80,80);
  border: 1px solid rgb(90,90,90);
  border-radius: 0.5vw;
  transition: ease 0.3s;
  cursor: pointer;
  font-family: Arial;
}

.editbtn:hover{
  color: rgb(190, 224, 145);
  border-color: rgb(190, 224, 145);
}

.editbtn.active {
  background-color: rgb(90, 29, 29);
  color: white;
}

.DeleteBut{
  position: absolute;
  top: 10px;
  right: 10px;
  color: rgb(210,210,210);
  background-color: rgb(80,80,80);
  border: 1px solid rgb(90,90,90);
  border-radius: 50%;
  width: 30px;
  height: 30px;
  transition: ease 0.3s;
  cursor: pointer;
  font-family: Arial;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

.DeleteBut:hover{
  color: rgb(155, 33, 33);
  border-color: rgb(155, 33, 33);
}

@media (max-width: 768px) {
  .CardDiv {
    width: 80vw;
    min-height: 50vw;
  }
  
  .AddDiv {
    width: 20vw;
    height: 8vw;
  }
}
</style>