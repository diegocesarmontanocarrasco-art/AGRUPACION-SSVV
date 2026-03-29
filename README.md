# AGRUPACION-SSVV
import React, { useState } from 'react';
import { base44 } from '@/api/base44Client';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Plus, Search, FileSpreadsheet } from 'lucide-react';
import { toast } from 'sonner';

import RecordForm from '@/components/medical/RecordForm';
import RecordsTable from '@/components/medical/RecordsTable';
import MonthlyStats from '@/components/medical/MonthlyStats';
import MonthFilter from '@/components/medical/MonthFilter';

export default function Home() {
  const [isFormOpen, setIsFormOpen] = useState(false);
  const [editingRecord, setEditingRecord] = useState(null);
  const [searchTerm, setSearchTerm] = useState('');
  const [selectedMonth, setSelectedMonth] = useState(new Date().getMonth() + 1);
  const [selectedYear, setSelectedYear] = useState(new Date().getFullYear());

  const queryClient = useQueryClient();

  const { data: records = [], isLoading } = useQuery({
    queryKey: ['medical-records'],
    queryFn: () => base44.entities.MedicalRecord.list('-order_number'),
  });

  const createMutation = useMutation({
    mutationFn: (data) => base44.entities.MedicalRecord.create(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['medical-records'] });
      toast.success('Registro creado exitosamente');
      setIsFormOpen(false);
    },
  });

  const updateMutation = useMutation({
    mutationFn: ({ id, data }) => base44.entities.MedicalRecord.update(id, data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['medical-records'] });
      toast.success('Registro actualizado');
      setIsFormOpen(false);
      setEditingRecord(null);
    },
  });

  const deleteMutation = useMutation({
    mutationFn: (id) => base44.entities.MedicalRecord.delete(id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['medical-records'] });
      toast.success('Registro eliminado');
    },
  });

  // Filter records
  const filteredRecords = records.filter(record => {
    const matchesSearch = !searchTerm || 
      record.full_name?.toLowerCase().includes(searchTerm.toLowerCase()) ||
      record.diagnosis?.toLowerCase().includes(searchTerm.toLowerCase()) ||
      record.cie_code?.toLowerCase().includes(searchTerm.toLowerCase());
    
    const matchesMonth = selectedMonth === 0 || record.month === selectedMonth;
    const matchesYear = record.year === selectedYear;
    
    return matchesSearch && matchesMonth && matchesYear;
  });

  const handleSave = (data) => {
    if (editingRecord) {
      updateMutation.mutate({ id: editingRecord.id, data });
    } else {
      createMutation.mutate(data);
    }
  };

  const handleEdit = (record) => {
    setEditingRecord(record);
    setIsFormOpen(true);
  };

  const handleDelete = (id) => {
    if (confirm('¿Está seguro de eliminar este registro?')) {
      deleteMutation.mutate(id);
    }
  };

  const nextOrderNumber = records.length > 0 
    ? Math.max(...records.map(r => r.order_number || 0)) + 1 
    : 1;

  return (
    <div className="min-h-screen relative">
      {/* Background with medical cross watermark */}
      <div className="fixed inset-0 bg-gradient-to-br from-gray-50 via-white to-green-50 -z-10">
        <div className="absolute inset-0 flex items-center justify-center opacity-[0.04]">
          <svg viewBox="0 0 200 200" className="w-[600px] h-[600px]">
            <rect x="80" y="20" width="40" height="160" fill="#DC2626" rx="4"/>
            <rect x="20" y="80" width="160" height="40" fill="#DC2626" rx="4"/>
          </svg>
        </div>
      </div>

      <div className="max-w-[1600px] mx-auto px-4 py-6">
        {/* Header */}
        <div className="bg-gradient-to-r from-green-800 via-green-700 to-green-800 rounded-xl p-6 mb-6 shadow-lg">
          <div className="flex items-center justify-between flex-wrap gap-4">
            <div className="flex items-center gap-4">
              <div className="w-14 h-14 bg-white rounded-full flex items-center justify-center shadow-md">
                <svg viewBox="0 0 100 100" className="w-10 h-10">
                  <rect x="40" y="10" width="20" height="80" fill="#DC2626" rx="2"/>
                  <rect x="10" y="40" width="80" height="20" fill="#DC2626" rx="2"/>
                </svg>
              </div>
              <div>
                <h1 className="text-2xl md:text-3xl font-bold text-white">
                  Libro de Registro de Prestaciones Médicas
                </h1>
                <p className="text-green-100 text-sm">
                  Sanidad Militar - Ejército Argentino
                </p>
              </div>
            </div>
            <Button
              onClick={() => {
                setEditingRecord(null);
                setIsFormOpen(true);
              }}
              className="bg-white text-green-800 hover:bg-green-50 font-semibold shadow-md"
            >
              <Plus className="w-5 h-5 mr-2" />
              Nuevo Registro
            </Button>
          </div>
        </div>

        {/* Filters and Search */}
        <div className="flex flex-wrap items-center justify-between gap-4 mb-6">
          <MonthFilter
            selectedMonth={selectedMonth}
            selectedYear={selectedYear}
            onMonthChange={setSelectedMonth}
            onYearChange={setSelectedYear}
          />
          
          <div className="flex items-center gap-3 bg-white p-2 rounded-lg shadow-sm border border-gray-200">
            <Search className="w-5 h-5 text-gray-400 ml-2" />
            <Input
              placeholder="Buscar por nombre, diagnóstico o CIE..."
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
              className="border-0 w-64 focus-visible:ring-0"
            />
          </div>
        </div>

        {/* Monthly Stats */}
        <MonthlyStats 
          records={filteredRecords} 
          selectedMonth={selectedMonth}
          selectedYear={selectedYear}
        />

        {/* Records Table */}
        <div className="bg-white rounded-xl shadow-lg p-4">
          <div className="flex items-center justify-between mb-4">
            <div className="flex items-center gap-2">
              <FileSpreadsheet className="w-5 h-5 text-green-700" />
              <h2 className="font-bold text-green-800">
                Registros ({filteredRecords.length})
              </h2>
            </div>
          </div>
          
          <RecordsTable
            records={filteredRecords}
            onEdit={handleEdit}
            onDelete={handleDelete}
            isLoading={isLoading}
          />
        </div>

        {/* Form Modal */}
        <RecordForm
          isOpen={isFormOpen}
          onClose={() => {
            setIsFormOpen(false);
            setEditingRecord(null);
          }}
          onSave={handleSave}
          record={editingRecord}
          nextOrderNumber={nextOrderNumber}
        />
      </div>
    </div>
  );
}
