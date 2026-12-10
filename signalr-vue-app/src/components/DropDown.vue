<template>
  <div class="select-field">
    <label>
    <span>{{ label }}</span>
    <select v-model="selected">
      <option v-for="option in options" :key="option.value" :value="option.value" :disabled="option.disabled">
        {{ option.label }}
      </option>
    </select>
    </label>
  </div>
</template>

<script lang="ts">
import { defineComponent, PropType } from "vue";

export default defineComponent({
  name: "DropDown",
  props: {
    label: {
      type: String,
      required: true,
    },
    options: {
      type: Array as PropType<Array<{ label: string; value: string | number }>>,
      required: true,
    },
    modelValue: {
      type: [String, Number],
      default: null,
    },
  },
  emits: ["update:modelValue", "change"],
  computed: {
    selected: {
      get(): string | number | null {
        return this.modelValue;
      },
      set(value: string | number) {
        this.$emit("update:modelValue", value);
        this.$emit("change", value);
      },
    },
  },
});
</script>

<style scoped>

select {
  margin: 10px;
  padding: 5px;
}

</style>