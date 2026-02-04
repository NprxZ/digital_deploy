<template>
    <AuthLayout>
        <div class="space-y-6">
            <!-- Header -->
            <div class="flex justify-between items-center">
                <div>
                    <h1 class="text-3xl font-bold text-gray-900">Bitácora de Actividad</h1>
                    <p class="mt-1 text-sm text-gray-600">Registro de acciones realizadas en el sistema</p>
                </div>
                <a :href="route('admin.bitacora.export-actividad')" 
                   class="inline-flex items-center px-4 py-2 bg-primary text-white rounded-lg hover:bg-blue-700 transition">
                    <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                    </svg>
                    Exportar CSV
                </a>
            </div>

            <!-- Filtros -->
            <div class="bg-white shadow rounded-lg p-6">
                <form @submit.prevent="applyFilters" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-4">
                    <!-- Búsqueda -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Buscar</label>
                        <input 
                            v-model="form.search" 
                            type="text" 
                            placeholder="Buscar en acción o detalle..."
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary"
                        />
                    </div>

                    <!-- Módulo -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Módulo</label>
                        <select 
                            v-model="form.modulo"
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary"
                        >
                            <option value="">Todos</option>
                            <option v-for="modulo in modulos" :key="modulo" :value="modulo">{{ modulo }}</option>
                        </select>
                    </div>

                    <!-- Acción -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Acción</label>
                        <select 
                            v-model="form.accion"
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary"
                        >
                            <option value="">Todas</option>
                            <option v-for="accion in acciones" :key="accion" :value="accion">{{ accion }}</option>
                        </select>
                    </div>

                    <!-- Fecha Desde -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Desde</label>
                        <input 
                            v-model="form.fecha_desde" 
                            type="date"
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary"
                        />
                    </div>

                    <!-- Fecha Hasta -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Hasta</label>
                        <input 
                            v-model="form.fecha_hasta" 
                            type="date"
                            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary"
                        />
                    </div>

                    <!-- Botones -->
                    <div class="lg:col-span-5 flex gap-2">
                        <button 
                            type="submit"
                            class="px-4 py-2 bg-primary text-white rounded-lg hover:bg-blue-700 transition"
                        >
                            Aplicar Filtros
                        </button>
                        <button 
                            type="button"
                            @click="clearFilters"
                            class="px-4 py-2 bg-gray-200 text-gray-700 rounded-lg hover:bg-gray-300 transition"
                        >
                            Limpiar
                        </button>
                    </div>
                </form>
            </div>

            <!-- Tabla -->
            <div class="bg-white shadow rounded-lg overflow-hidden">
                <div class="overflow-x-auto">
                    <table class="min-w-full divide-y divide-gray-200">
                        <thead class="bg-gray-50">
                            <tr>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">ID</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Usuario</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Módulo</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Acción</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Estado</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">IP</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Fecha</th>
                                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Detalle</th>
                            </tr>
                        </thead>
                        <tbody class="bg-white divide-y divide-gray-200">
                            <tr v-for="actividad in actividades.data" :key="actividad.id" class="hover:bg-gray-50">
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                    {{ actividad.id }}
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                                    {{ actividad.usuario?.email || 'N/A' }}
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                                    <span class="px-2 py-1 text-xs font-medium rounded-full bg-blue-100 text-blue-800">
                                        {{ actividad.modulo }}
                                    </span>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                                    {{ actividad.accion }}
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap">
                                    <span 
                                        :class="actividad.exito ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'" 
                                        class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full"
                                    >
                                        {{ actividad.exito ? 'Éxito' : 'Fallido' }}
                                    </span>
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                                    {{ actividad.ip || 'N/A' }}
                                </td>
                                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                                    {{ formatDate(actividad.created_at) }}
                                </td>
                                <td class="px-6 py-4 text-sm text-gray-500">
                                    <button 
                                        @click="showDetails(actividad)"
                                        class="text-primary hover:text-blue-700"
                                    >
                                        Ver detalle
                                    </button>
                                </td>
                            </tr>
                            <tr v-if="actividades.data.length === 0">
                                <td colspan="8" class="px-6 py-4 text-center text-sm text-gray-500">
                                    No se encontraron registros
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>

                <!-- Paginación -->
                <div v-if="actividades.data.length > 0" class="bg-white px-4 py-3 border-t border-gray-200 sm:px-6">
                    <div class="flex items-center justify-between">
                        <div class="text-sm text-gray-700">
                            Mostrando 
                            <span class="font-medium">{{ actividades.from }}</span>
                            a 
                            <span class="font-medium">{{ actividades.to }}</span>
                            de 
                            <span class="font-medium">{{ actividades.total }}</span>
                            resultados
                        </div>
                        <div class="flex gap-2">
                            <a 
                                v-for="link in actividades.links" 
                                :key="link.label"
                                :href="link.url"
                                :class="[
                                    'px-3 py-2 text-sm rounded-lg',
                                    link.active ? 'bg-primary text-white' : 'bg-white text-gray-700 hover:bg-gray-50',
                                    !link.url ? 'opacity-50 cursor-not-allowed' : ''
                                ]"
                                v-html="link.label"
                            />
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Modal de Detalles -->
        <div v-if="showModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50" @click="showModal = false">
            <div class="bg-white rounded-lg p-6 max-w-2xl w-full mx-4" @click.stop>
                <div class="flex justify-between items-center mb-4">
                    <h3 class="text-lg font-bold text-gray-900">Detalles de la Actividad</h3>
                    <button @click="showModal = false" class="text-gray-400 hover:text-gray-600">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                        </svg>
                    </button>
                </div>
                <div v-if="selectedActividad" class="space-y-3">
                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <p class="text-sm font-medium text-gray-500">ID</p>
                            <p class="text-sm text-gray-900">{{ selectedActividad.id }}</p>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-gray-500">Usuario</p>
                            <p class="text-sm text-gray-900">{{ selectedActividad.usuario?.email || 'N/A' }}</p>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-gray-500">Módulo</p>
                            <p class="text-sm text-gray-900">{{ selectedActividad.modulo }}</p>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-gray-500">Acción</p>
                            <p class="text-sm text-gray-900">{{ selectedActividad.accion }}</p>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-gray-500">Estado</p>
                            <span 
                                :class="selectedActividad.exito ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'" 
                                class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full"
                            >
                                {{ selectedActividad.exito ? 'Éxito' : 'Fallido' }}
                            </span>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-gray-500">IP</p>
                            <p class="text-sm text-gray-900">{{ selectedActividad.ip || 'N/A' }}</p>
                        </div>
                        <div v-if="selectedActividad.target_tabla">
                            <p class="text-sm font-medium text-gray-500">Tabla Afectada</p>
                            <p class="text-sm text-gray-900">{{ selectedActividad.target_tabla }}</p>
                        </div>
                        <div v-if="selectedActividad.target_id">
                            <p class="text-sm font-medium text-gray-500">ID Afectado</p>
                            <p class="text-sm text-gray-900">{{ selectedActividad.target_id }}</p>
                        </div>
                        <div class="col-span-2">
                            <p class="text-sm font-medium text-gray-500">Fecha</p>
                            <p class="text-sm text-gray-900">{{ formatDate(selectedActividad.created_at) }}</p>
                        </div>
                        <div class="col-span-2">
                            <p class="text-sm font-medium text-gray-500">User Agent</p>
                            <p class="text-sm text-gray-900 break-all">{{ selectedActividad.user_agent || 'N/A' }}</p>
                        </div>
                        <div class="col-span-2">
                            <p class="text-sm font-medium text-gray-500">Detalle</p>
                            <p class="text-sm text-gray-900">{{ selectedActividad.detalle || 'Sin detalles' }}</p>
                        </div>
                        <div v-if="selectedActividad.meta_json" class="col-span-2">
                            <p class="text-sm font-medium text-gray-500">Metadata</p>
                            <pre class="text-xs text-gray-900 bg-gray-50 p-2 rounded mt-1 overflow-x-auto">{{ JSON.stringify(selectedActividad.meta_json, null, 2) }}</pre>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthLayout>
</template>

<script setup>
import { ref, reactive } from 'vue';
import { router } from '@inertiajs/vue3';
import AuthLayout from '@/Layouts/AuthLayout.vue';

const props = defineProps({
    actividades: Object,
    modulos: Array,
    acciones: Array,
    filters: Object,
});

const form = reactive({
    search: props.filters?.search || '',
    modulo: props.filters?.modulo || '',
    accion: props.filters?.accion || '',
    fecha_desde: props.filters?.fecha_desde || '',
    fecha_hasta: props.filters?.fecha_hasta || '',
});

const showModal = ref(false);
const selectedActividad = ref(null);

function applyFilters() {
    router.get(route('admin.bitacora.actividad'), form, {
        preserveState: true,
        preserveScroll: true,
    });
}

function clearFilters() {
    form.search = '';
    form.modulo = '';
    form.accion = '';
    form.fecha_desde = '';
    form.fecha_hasta = '';
    applyFilters();
}

function formatDate(date) {
    return new Date(date).toLocaleString('es-MX', {
        year: 'numeric',
        month: 'short',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit'
    });
}

function showDetails(actividad) {
    selectedActividad.value = actividad;
    showModal.value = true;
}
</script>