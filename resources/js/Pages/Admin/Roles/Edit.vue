<template>
    <AuthLayout>
        <div class="max-w-4xl mx-auto space-y-6">
            <!-- Header -->
            <div class="flex items-center justify-between">
                <div>
                    <h1 class="text-3xl font-bold text-gray-900">Editar Rol</h1>
                    <p class="mt-1 text-sm text-gray-600">Modifica el rol "{{ rol.nombre }}"</p>
                </div>
                <a :href="route('admin.roles.index')" class="inline-flex items-center px-4 py-2 border border-gray-300 shadow-sm text-sm font-medium rounded-md text-gray-700 bg-white hover:bg-gray-50">
                    <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
                    </svg>
                    Volver
                </a>
            </div>

            <!-- Formulario -->
            <form @submit.prevent="submit" class="bg-white shadow rounded-lg">
                <div class="p-6 space-y-6">
                    <!-- Información Básica -->
                    <div class="grid grid-cols-1 gap-6">
                        <!-- Nombre -->
                        <div>
                            <label for="nombre" class="block text-sm font-medium text-gray-700">
                                Nombre del Rol <span class="text-red-500">*</span>
                            </label>
                            <input
                                v-model="form.nombre"
                                id="nombre"
                                type="text"
                                required
                                maxlength="50"
                                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary focus:ring-primary sm:text-sm"
                                :class="{ 'border-red-500': errors.nombre }"
                            />
                            <p v-if="errors.nombre" class="mt-1 text-sm text-red-600">{{ errors.nombre }}</p>
                        </div>

                        <!-- Descripción -->
                        <div>
                            <label for="descripcion" class="block text-sm font-medium text-gray-700">
                                Descripción
                            </label>
                            <textarea
                                v-model="form.descripcion"
                                id="descripcion"
                                rows="3"
                                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-primary focus:ring-primary sm:text-sm"
                                :class="{ 'border-red-500': errors.descripcion }"
                            ></textarea>
                            <p v-if="errors.descripcion" class="mt-1 text-sm text-red-600">{{ errors.descripcion }}</p>
                        </div>
                    </div>

                    <!-- Permisos -->
                    <div>
                        <div class="flex items-center justify-between mb-4">
                            <label class="block text-sm font-medium text-gray-700">
                                Permisos Asignados
                            </label>
                            <div class="flex gap-2">
                                <button
                                    type="button"
                                    @click="selectAllPermisos"
                                    class="text-sm text-primary hover:text-blue-900"
                                >
                                    Seleccionar todos
                                </button>
                                <span class="text-gray-300">|</span>
                                <button
                                    type="button"
                                    @click="deselectAllPermisos"
                                    class="text-sm text-primary hover:text-blue-900"
                                >
                                    Deseleccionar todos
                                </button>
                            </div>
                        </div>

                        <div class="border border-gray-200 rounded-md p-4 max-h-96 overflow-y-auto">
                            <div v-if="permisos.length === 0" class="text-center py-8 text-gray-500">
                                No hay permisos disponibles
                            </div>
                            <div v-else class="grid grid-cols-1 md:grid-cols-2 gap-3">
                                <div
                                    v-for="permiso in permisos"
                                    :key="permiso.id"
                                    class="flex items-start"
                                >
                                    <input
                                        :id="`permiso-${permiso.id}`"
                                        v-model="form.permisos"
                                        :value="permiso.id"
                                        type="checkbox"
                                        class="h-4 w-4 text-primary focus:ring-primary border-gray-300 rounded mt-1"
                                    />
                                    <label
                                        :for="`permiso-${permiso.id}`"
                                        class="ml-3 block cursor-pointer"
                                    >
                                        <span class="text-sm font-medium text-gray-900">{{ permiso.clave }}</span>
                                        <p v-if="permiso.descripcion" class="text-xs text-gray-500">{{ permiso.descripcion }}</p>
                                    </label>
                                </div>
                            </div>
                        </div>
                        <p class="mt-2 text-sm text-gray-500">
                            {{ form.permisos.length }} permiso(s) seleccionado(s)
                        </p>
                    </div>
                </div>

                <!-- Botones de Acción -->
                <div class="bg-gray-50 px-6 py-4 flex justify-end gap-3 rounded-b-lg">
                    <a
                        :href="route('admin.roles.index')"
                        class="px-4 py-2 border border-gray-300 rounded-md text-sm font-medium text-gray-700 hover:bg-gray-50"
                    >
                        Cancelar
                    </a>
                    <button
                        type="submit"
                        :disabled="processing"
                        class="px-4 py-2 bg-primary border border-transparent rounded-md text-sm font-medium text-white hover:bg-blue-700 disabled:opacity-50"
                    >
                        {{ processing ? 'Guardando...' : 'Actualizar Rol' }}
                    </button>
                </div>
            </form>
        </div>
    </AuthLayout>
</template>

<script setup>
import { reactive, ref } from 'vue';
import { router } from '@inertiajs/vue3';
import AuthLayout from '@/Layouts/AuthLayout.vue';

const props = defineProps({
    rol: Object,
    permisos: Array,
});

const form = reactive({
    nombre: props.rol.nombre,
    descripcion: props.rol.descripcion || '',
    permisos: props.rol.permisos?.map(p => p.id) || [],
});

const errors = ref({});
const processing = ref(false);

function selectAllPermisos() {
    form.permisos = props.permisos.map(p => p.id);
}

function deselectAllPermisos() {
    form.permisos = [];
}

function submit() {
    processing.value = true;
    errors.value = {};

    router.put(route('admin.roles.update', props.rol.id), form, {
        onSuccess: () => {
            // Redirige automáticamente
        },
        onError: (err) => {
            errors.value = err;
            processing.value = false;
        },
        onFinish: () => {
            processing.value = false;
        },
    });
}
</script>